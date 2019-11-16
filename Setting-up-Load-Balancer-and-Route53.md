## What do we do?
What we did before, we do again, except this time it's more annoying and slightly harder to troubleshoot as Terraform's documentation is usually on point, but sometimes lacks the depth and details you need to really comprehend the issue at hand. Regardless, starting from the route53.tf:

## Route53

Probably the easiest to do as it's pretty much 1:1 with the GUI version.

First, let's create the primary zone for our DNS entries:

```
data "aws_route53_zone" "primary" {
name = "downtimerus.net."
}
```

Now we create the basic type A record:

```
resource "aws_route53_record" "www" {
zone_id = "${data.aws_route53_zone.primary.zone_id}"
name    = "downtimerus.net"
type    = "A"
}
```

I'd like to stop here for a second. In zone_id you'll notice that we're using the first part, data entry for route53 zone. Next we assign the name as our domain and we give it type A. Now... isn't it a bit short? Where is an IP? How can Route53 know to route any records... in any direction?

For this, we'll need to remember about attaching Load Balancers to Route53. To do so, we just need the Load Balancer's DNS Name, which usually is a long string on numbers and letters. Let's add it to the code with an "alias," just like in the GUI:

```
alias {
name                   = "${aws_elb.main.dns_name}"
zone_id                = "${aws_elb.main.zone_id}"
evaluate_target_health = true
}
```

And so we're adding the DNS Name as Alias for Type A record in Route53, and we're specifying this particular zone_id where our Load Balancer exists. We don't have to evaluate target's health, but we should.

Lastly, we need a CNAME so that "www.downtimerus.net" and "downtimerus.net" return the same site:

```
resource "aws_route53_record" "cname" {
zone_id = "${data.aws_route53_zone.primary.zone_id}"
name    = "www.downtimerus.net"
type    = "CNAME"
ttl     = "300"
records = ["downtimerus.net"]
}
```

That's it, Route53 done in just 1x"data" and 2x"resource"

## ACM Certificate

Generating an ACM certificate through Terraform is actually surprisingly straightforward, first we create a main resource for the domain name and specifying how we'd like to validate said domain:

```
resource "aws_acm_certificate" "main" {
domain_name = "downtimerus.net"
subject_alternative_names = ["*.downtimerus.net"]
validation_method = "DNS"
}
```

Next, just like in Route53, we create a zone:

```
data "aws_route53_zone" "validation" {
name = "downtimerus.net."
}
```

Since we have the zone and the domain, we can now properly validate it. Let's see now

```
resource "aws_route53_record" "validation" {
name = "${aws_acm_certificate.main.domain_validation_options[0].resource_record_name}"
type = "${aws_acm_certificate.main.domain_validation_options[0].resource_record_type}"
zone_id = "${data.aws_route53_zone.validation.zone_id}"
records = ["${aws_acm_certificate.main.domain_validation_options[0].resource_record_value}"]
ttl = 300
}
```

We're taking the type and the name of the certificate from the certificate itself and the zone_id from the resource we have just created. The "records" part will be populated with the records that need to be input to Route53 for DNS validation to be successful.

Now only one thing remains:

```
resource "aws_acm_certificate_validation" "main" {
certificate_arn = "${aws_acm_certificate.main.arn}"
validation_record_fqdns = ["${aws_route53_record.validation.*.fqdn}"]
}
```

Validation records will be Fully Qualified Domain Name Servers, just as intended.

Executing this simple code will create a zone for the certificate, bind it to the domain name, establish how to validate it, and validate the domain through the DNS - Route53

## Load Balancer

Last, but certainly not least, and personally somehow the most annoying piece. Let's first create the Load Balancer and give it an availability zone:

```
resource "aws_elb" "main" {
name               = "elastic_lb"
availability_zones = ["us-west-2b"]
}
```

Alright, that will not take us far, so let's add a listener - service that Load Balancer listens for and redirects traffic to:

```
listener {
instance_port     = 80
instance_protocol = "http"
lb_port           = 80
lb_protocol       = "http"
}
```

Right, but we also need an HTTPS. Syntax is similar BUT we will also utilize the ACM Certificate we have just generated:

```
listener {
instance_port     = 443
instance_protocol = "http"
lb_port           = 443
lb_protocol       = "http"
acm_certificate_arn = "${aws_acm_certificate.default.0.arn}"
}
```

Now, you certainly don't have to, but most certainly should add a health_check to the Load Balancer. It will periodically check the instances and ensure that they can all receive internet traffic and respond with the right information:

```
health_check {
healthy_threshold   = 2
unhealthy_threshold = 2
timeout             = 3
target              = "HTTP:80/"
interval            = 30
}
```

For us the target is HTTP:80, which means the Load Balancer will be simply checking if our website is available and online. It will check that every 30 seconds, and 2 failed checks will mark the instance as unhealthy and essentially take it out of the Load Balancer. Instance will have to pass 2 checks to be considered healthy again.

Now, the last part - instances. We need something to actually operate our website, database, access:

```
instances                   = ["${aws_instance.project1-app.id}"]
cross_zone_load_balancing   = true
idle_timeout                = 400
connection_draining         = true
connection_draining_timeout = 400
```

We're simply adding all instances for the app, so that whenever an user tries to get to the app they will be redirected to one of the servers being online. The "aws_instance" part comes from the file responsible for EC2 instances and servers. Terraform is smart enough to pull this information out of another file in the same directory, so that you don't have to worry about creating more records, data, or modules.

Now we just put all this code together, and our Load Balancer code is all done!