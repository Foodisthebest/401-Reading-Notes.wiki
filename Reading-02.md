# Readings: Cloud Security Principles and Frameworks

Below you will find reading materials and additional resources that support today’s topic and the upcoming lecture.

- This topic relates to GRC principals, especially with how data is stored, used, and protected.
 
**Reading**

[AWS Architecture Blog - Compute Abstractions on AWS: A Visual Story](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)

**Bookmark and Review**

- [13 Compliance Frameworks for Cloud-based Orgs](https://www.horangi.com/blog/13-compliance-frameworks-for-cloud-based-organizations)
- [Cloud Security Alliance (CSA)](https://cloudsecurityalliance.org/)
- [Cloud Controls Matrix (CCM)](https://cloudsecurityalliance.org/research/cloud-controls-matrix/)
- [CSA Security Guidance for Cloud Computing](https://cloudsecurityalliance.org/research/guidance/)

_**Explain the levels of abstraction in AWS to someone without a technical background.**_

The important thing to note is that as the level of abstraction gets higher, the less control over everything a user will have over their "computer" and data. Also, the higher the abstraction, the less technical knowledge one needs to use the service. In general, there's two spaces: _consumer space_ and _provider space_, with the provider being AWS. The higher the levels of abstraction has AWS controlling everything.
- The **first** level of abstraction would be _bare metal_, i.e. the PHYSICAL computer that is being simulated on Amazon's servers.
- The **second** level would be _Amazon Lightsail_ and _Amazon EC2_, which allows users to operate virtual computers and manage their websites (like blogs) and web apps, using Amazon's servers.
- The **third** level is _Amazon EKS and ECS_, where users control a "container", which is a self-contained environment that virtualizes an OS, but not the computer itself. It has two virtual (logical) parts: a _control plane_, where a user controls data, and a _data plane_, where a user configures settings like CPU, Memory, Networks, and Storage.
- The **fourth** level is _AWS Lambda_, where users don't even control anything to run code. They just upload it and let AWS figure out how to run it.


_**What are the control plane and data plane responsible for in container abstraction?**_
-The _control plane_ shows the API, interfaces, and lifecycle containers.
- The _data plane_ gives capacity for the baremetal simulation (so CPU, memory, network, storage) so that a container can actually work and connect to a network.

_**Where does AWS Lambda fall in the layers of abstraction and what makes it so special?**_
- Lambda is the fourth level of abstraction and the special thing about it is that its event-driven model that allows it to run code at scale.

### Things I Want To Know More About

Who is actually expressing concern about the over-reliance on cloud technology? Also, why do IoT devices REQUIRE you to connect to their cloud service when they can easily allow you to use your own server or storage device? They know there's no inherent security because they sell your personal information to the government, and willingly hand over information to police that actually require search warrants. Why are people in the tech space selling out to governmental agencies so easily? 