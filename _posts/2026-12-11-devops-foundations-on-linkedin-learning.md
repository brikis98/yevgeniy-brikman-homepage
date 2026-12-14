---
layout: post
title: "I've published two new DevOps courses on LinkedIn Learning!"
tags:
- DevOps
- Software Delivery
- AWS
- Kubernetes
- Terraform
thumbnail_path: "blog/fundamentals-of-devops/devops-foundations-day-1-and-2.jpg"
header_image: "blog/fundamentals-of-devops/devops-foundations-day-1-and-2.jpg"
day_1_url: "https://www.linkedin.com/learning/devops-foundations-day-1-deploy-and-ship-software"
day_2_url: "https://www.linkedin.com/learning/devops-foundations-day-2-operating-and-scaling-production-systems"
---

Today, I'm happy to announce that my two new video courses on DevOps are now available on LinkedIn Learning!

1. _[DevOps Foundations Day 1: Deploy and Ship Software]({{ page.day_1_url }})_
1. _[DevOps Foundations Day 2: Operating and Scaling Production Systems]({{ page.day_2_url }})_

These courses cover the exact topics you need to master in the world of GenAI, where the bottleneck is no longer coding, but rather, your ability to:

* Build, test, and deploy software quickly
* Design systems that are reliable and resilient
* Secure your systems against AI-powered cybersecurity attacks

Much like my book, _[Fundamentals of DevOps and Software Delivery]({{ site.fundamentals_of_devops_url }})_, these courses will teach you about app orchestration (VMs, containers/Kubernetes, serverless), infrastructure as code (Terraform/OpenTofu, Packer, Ansible), CI/CD, observability, networking, encryption, server hardening, and much more.  And as with the book, the idea is to _learn by doing_. Instead of only watching videos, the courses include dozens of hands-on labs which have you writing real code and running real systems.

So why _two_ courses? And what are Day 1 and Day 2?

## Day 1: Deploy and Ship Software

{% include figure.html path="projects/devops-foundations-day-1.jpg" alt="DevOps Foundations Day 1: Deploy and Ship Software" url=page.day_1_url %}

Let's say you've just finished writing an app. It works great on your computer. Now, how do you deploy this app so that your customers can access it?

That's what [Day 1]({{ page.day_1_url }}) is all about. You'll get to try out a number of different ways of
deploying the app and see for yourself what the trade-offs are between them.

* Running the app on premises and in the cloud (AWS)
* Building virtual machine (VM) images with Packer and deploying a fleet of VMs
* Packaging the app as a Docker image and deploying it to a Kubernetes cluster
* Deploying and scaling microservices using container orchestration
* Building and deploying a serverless web app
* Running the app using a Platform as a Service (PaaS)

## Day 2: Operating and Scaling Production Systems

{% include figure.html path="projects/devops-foundations-day-2.jpg" alt="DevOps Foundations Day 2: Operating and Scaling Production Systems" url=page.day_2_url %}

Congrats, your app is up and running! You go home, have dinner, go to bed, and at 3 AM, your phone rings.
Your app is down.

How do you figure out what went wrong? How do you get the app back up and running? And, perhaps most importantly,
how do you make sure you get to sleep through the night tomorrow?

Welcome to [Day 2]({{ page.day_2_url }}). This is where you learn how to operate and scale the app over time.

* Managing infrastructure as code with Terraform, OpenTofu, Pulumi, and Ansible
* Improving observability using metrics, logs, distributed tracing, and structured events
* Setting up alerts, handling incidents, and applying Site Reliability Engineering (SRE) practices
* Configuring networking, including VPCs, VPNs, DNS, and service meshes
* Managing secrets and encrypting data at rest and in transit
* Automating builds, tests, and deployments in a CI/CD pipeline

## Try them out!

If you've been looking for a way to get some hands-on experience with DevOps, give the
_[Day 1]({{ page.day_1_url }})_ and _[Day 2]({{ page.day_2_url }})_ courses a try. I'd love to hear how it goes!
