---
title: Arista Southwest Region Newsletter
description: Stay up to date with the latest Arista EOS releases, security advisories, and field notices from Arista. 
---



![Image Placement](img/Arista_Logo_copy.png)

# Arista Southwest Region Newsletter

Welcome to the December 2026 Newsletter for Arista customers in the U.S. Southwest Region! 

We welcome your feedback on the newsletter. If you have any ideas or suggestions on how to improve the newsletter, please reach out to [southwest@arista.com](mailto:southwest@arista.com){: target="_blank" }.  

---


## Leadership Perspectives — Recent Blogs from Arista Leadership

<div class="grid cards" markdown>

-   **Real-Time AI Inferencing Demands a Distributed Front-End Network**
    ---
    *Nov 17th, 2026: Tyson Lamoreaux and Brendan Gibbs explain how
    distributed front-end networks using Arista EOS and the R4
    portfolio bring AI inference closer to users to cut latency and
    bypass power limits.*
    
    [Read Blog](https://blogs.arista.com/blog/real-time-ai-inferencing){: target="_blank" }




-   **Next-Gen Scale-Up Networking for AI Fabrics**
    ---
    *Oct 7th, 2026: Arihant Jain and Vijay Vusirikala detail Arista's open, Ethernet-based "Scale-Up" architecture that leverages the ESUN initiative and advanced liquid-cooled rack designs to link hundreds of AI accelerators into a single supercomputing instance without vendor lock-in.*
    
    [Read Blog](https://blogs.arista.com/blog/next-gen-scale-up-networking-for-ai-fabrics){: target="_blank" }


</div>

[Explore All Blogs](https://blogs.arista.com/blog){: target="_blank" }


---


## Southwest Region Tech Tip of the Month

!!! info "Proactive Visibility: Catching Brownouts with CloudVision Connectivity Monitor"
    <div style="font-size: 1.15em; line-height: 1.5;" markdown>
    
    Ever get a vague ticket that "the network feels slow," only to check
    your interfaces and see everything is green and up/up?

    Enter **CloudVision Connectivity Monitor**—continuous, end-to-end
    synthetic probing built right into EOS and visualized in real time
    inside CloudVision.

    **Why it matters:** Link-up status does not guarantee application
    health. Connectivity Monitor sends lightweight ICMP or HTTP probes
    from your Arista switches to critical internal apps, gateways, or
    external SaaS endpoints, streaming real-time **latency, jitter,
    packet loss, and HTTP response times** straight into CloudVision.
    Instead of guessing during a brownout, you get historical proof of
    whether the issue is on your LAN, your ISP, or the remote app.

    **Pro Tip:** Open any monitored device in CloudVision and navigate
    to **Connectivity Monitor** to view live and historical probe
    metrics alongside your other telemetry. Pair it with CloudVision
    **Event Notifications** to trigger an alert the moment packet loss
    or latency crosses your threshold—so you can spot a degrading WAN
    circuit before users even notice!
    </div>





---
## Featured Article

### Using ANTA to Evaluate Exposure to Security Vulnerabilities
By: Shayne Kelly, Systems Engineer
<br>

With the increase in security vulnerabilities because of the use of Artificial Intelligence and tools such as Mythos/Project Glasswing, it is becoming even more important to identify exposure to these vulnerabilities. Attacks are becoming more and more sophisticated and prevalent. As such, understanding which vulnerabilities you may be exposed to, is critical for Network Teams so they can respond appropriately and place resources where they are most needed. 

Arista has a wonderful Network Management Tool, CloudVision, that gives you real time data on exposure to bugs and vulnerabilities. In a previous newsletter article, we discussed how to remediate CVEs using Arista CloudVision, as part 1 of this discussion. But what if you don’t use CloudVision? How can you understand your exposure not just based upon the code that you are running on your devices, but also based upon the features that are in use and even the configuration of these features? 

Arista also has a wonderful tool that can help with this, it is called ANTA PSIRT tool. ANTA stands for Arista Network Testing Automation. It was originally developed to run various tests to check for network readiness in automated deployments. But this same framework can be used to check for security vulnerabilities by executing tests on Arista Devices. This is the link to the ANTA homepage

In this article, we will conclude our two part series on remediating CVEs on EOS devices by discussing the ANTA PSIRT CLI feature.

!!! note "Missed Part 1?"
    If you missed Part 1 on how to remediate CVEs using CloudVision, please review the **"October 2026"** Newsletter found in the **Past Newsletters** section on the top right of the page.

<br>
**Part 2: ANTA PSIRT**

The tests that are run are non-impacting. They run from a management server, or any physical or virtual machine that has access to the Arista Devices and is capable of executing python scripts. They basically consist of show commands and only require read-only access to the devices. The tests will check things like the hardware, device EOS version, running configuration and the configuration of various features (i.e. BGP, BFD, or device authentication configuration). Once these tests have been run the tool will evaluate the responses and then compile a report on the exposure of the devices that are in scope. 

I have used this tool quite extensively with my customers that do not use CloudVision. I have found it is instrumental in evaluating the vulnerability landscape and allowing them to prioritize the devices that need to be upgraded. One thing I really like about the tool is that you can set the scope, in terms of which devices you want to test. For example, if all of your Spine Devices have essentially the same configuration (aside from things like IP addresses and hostname), you can target just one device from each Data Center or logical area. This allows you to have a smaller report that will provide insights across all devices in that same logical or architectural area in your network. 

As you can see from the screenshot below, the report that outputs does an excellent job of providing a concise output showing the vulnerabilities that were tested and the outcome of each test. You can clearly see the amount of devices each test was run against and how many are affected. 

<br>

<figure markdown="span">
  ![First Pic](img/Dec-26-1.png)
  <figcaption>ANTA Advisory Assessment Summary</figcaption>
</figure> 

<br>

The report also provides a detailed section on each vulnerability, the results of the test and recommended remediations for each vulnerability (see below): 

<br>

<figure markdown="span">
  ![First Pic](img/Dec-26-2.png)
  <figcaption>ANTA Detailed Summary of Security Advisory 0156</figcaption>
</figure> 

<br>

In summation, this is a very efficient and effective tool to provide your team with the insights and information it needs to prioritize remediation for security vulnerabilities. Please reach out to your account team if you have any questions and would like to implement this tool in your environment. 

To learn more, click on the links below. 

- [ANTA PSIRT CLI Feature Usage](https://anta.arista.com/stable/security-advisory/usage/ ){ target="_blank" }

- [ANTA PSIRT CLI Feature Homepage](https://anta.arista.com/stable/){ target="_blank" }

---
 


## __*Upcoming Events*__  
Arista hosts various events throughout the year for you! Members of our team organize these informative events to showcase Arista's ability to not only help improve your network, but to also assist by providing a set of tools to improve your operations!  

Click on the boxes below to be directed to Arista's website for additional lists of Webinars and Events.


<div class="grid cards" markdown>

-   __Webinars__  

    --- 

    We make it easy for you to view products that are of interest, all virtually! Technical members of the team showcase outstanding explanations of the products. Click below to see our list of Webinars. 

    [Arista Webinars](https://www.arista.com/en/company/news/webinars){.md-button target="_blank"}

-   __Events__ 

    ---
    Join us in person to get a closer look at our list of products and solutions, as well as get the chance to meet members of the team. Click below to see our list of upcoming Events. 

    [Upcoming Events](https://www.arista.com/en/company/news/events){ .md-button target="_blank" }


</div>

--- 


## __*Software Updates*__
![Image Placement](img/software_upgrades_condensed.png)


*Stay informed on the latest software updates across all Arista products and services.*

|  Software    | Version      |  Release Date |
| :-----------: | :-----------: | :-----------: |
| __EOS__           | 4.34.9M <br> 4.33.11M <br> 4.35.7M | October 15th, 2026 <br> October 15th, 2026 <br> October 14th, 2026 |
| __CVP__           | Portal 2026.3.0.1 <br> Appliance 7.2.0 <br> Sensor 1.4.3 | October 27th, 2026 <br> July 2nd, 2026 <br> September 3rd, 2026 |
| __DMF__           | 8.9.1 | October 20th, 2026 |
| __CV-CUE__         | 2026.3.0 | October 12th, 2026 |
| __Arista NDR__     | 5.3.5 | July 16th, 2025 |
| __TerminAttr__     | 1.46.2 | October 12th, 2026 |
| __VeloCloud SD-WAN__ <br>Orchestrator/Gateway/Edge | 7.0.0 | July, 2026 |

[View All Latest Software Updates](https://www.arista.com/en/support/software-download){: .md-button .md-button--primary target="_blank" }



---

## __* Security Advisories and Field Notices*__

![Image Placement](img/Security_image_2.png)

*Stay informed on the latest platform security and field notice updates. For more information on Arista's statement on AI-Enhanced Security and Resilience regarding Mythos and project Glasswing, [click here.](https://www.arista.com/assets/data/pdf/glasswing/QA-Project-Mythos-Glasswing.pdf){: target="_blank" }*

### **Security Advisories**
* To View the **Latest Arista PSIRT Advisories**, click the following link — [Arista PSIRT Advisories](https://www.arista.com/en/support/advisories-notices){: target="_blank" } <br> 

<br>

* **Are you a CloudVision Customer?** Leverage the following workflow to remediate PSIRTs affecting your EOS devices <br> 
       - Configure **Event Notifications** to be alerted as new PSIRTs are released — [CloudVision Event Notifications](https://www.arista.io/help/articles/events-configure-notifications){: target="_blank" } <br>
       - View the **Compliance Dashboard** to see a list of impacted devices, an overview of each CVE, and remediation next steps — [CloudVision Compliance Dashboard](https://www.arista.io/help/articles/devices-compliance-bug-cve){: target="_blank" } <br>
       - Upgrade EOS devices using the **Software Management Studio** to resolve threats from impacted devices — [CloudVision Software Management Studio](https://www.arista.io/help/articles/provisioning-studios-built-in-software){: target="_blank" } <br>    

<br>

* **Not a CloudVision Customer?** Leverage the Arista ANTA PSIRT CLI workflow to generate a report that illustrates which CVEs are impacting your devices — [ANTA PSIRT CLI Feature](https://anta.arista.com/stable/security-advisory/usage/){: target="_blank" } <br> 
       - Visit **Labs.Arista.com** to try out the ANTA PSIRT CLI Feature Today — [ANTA PSIRT Assessment Lab](https://labs.arista.com/labs#tech-lib-tab-no-module){: target="_blank" } <br>
<br>

### **Field Notices**
- **CloudVision On-Prem Kubernetes API Server** — [Field Notice 0148](https://www.arista.com/en/support/advisories-notices/field-notice/25223-field-notice-0148){: target="_blank" } <br> *(November 23rd, 2026)*
- **eMudhra Intermediate CA key compromise** — [Field Notice 0147](https://www.arista.com/en/support/advisories-notices/field-notice/25222-field-notice-0147){: target="_blank" } <br> *(November 23rd, 2026)*
- **VeloCloud Edge devices Man in the Middle attacks exposure** — [Field Notice 0146](https://www.arista.com/en/support/advisories-notices/field-notice/25175-field-notice-0146){: target="_blank" } <br> *(November 17th, 2026)*
- **Arista Infrastructure services transitioning to Dual Stack IPv4 IPv6 for AP to Cloud Connectivity** — [Field Notice 0145](https://www.arista.com/en/support/advisories-notices/field-notice/25059-field-notice-0145){: target="_blank" } <br> *(November 10th, 2026)*
- **Canada Permanent Daylight Savings Time** — [Field Notice 0144](https://www.arista.com/en/support/advisories-notices/field-notice/25022-field-notice-0144){: target="_blank" } <br> *(November 3rd, 2026)*
<br>

[View All of the Latest Advisories & Notices](https://www.arista.com/en/support/advisories-notices){: .md-button .md-button--primary target="_blank" }


---




## __* Product Updates*__

![Image Placement](img/Product_image.png)

*Stay up to date on all new Arista Product Releases, as well as End of Sale/End of Support Notices.*

### **New Product Releases** 
* **Q4 2026** — [Rack-Scale Architectures for Scale-Up and Scale-Out AI Fabrics ](https://www.arista.com/en/company/news/press-release/24818-pr-20261007 ){: target="_blank" }

###  **End of Sale / End of Software Support**
- **October 27th, 2026** — [DCA-DM-AN660](https://www.arista.com/en/support/advisories-notices/endofsale){: target="_blank" }
- **October 23rd, 2026** — [EOS-4.31 Train](https://www.arista.com/en/support/advisories-notices/endofsale){: target="_blank" }
- **October 6th, 2026** — [2025.1 Train](https://www.arista.com/en/support/advisories-notices/endofsale){: target="_blank" }



<br>

[View All Latest End of Sale & Support Notices](https://www.arista.com/en/support/advisories-notices/endofsale){: .md-button .md-button--primary target="_blank" }


---

## Did You Know? 
Arista has revamped their certifications! The new **Arista Certified Engineer (ACE)** program is now organized by specific tracks like Cloud Data Center, Campus, and Automation to better align with your job role.

![Image Placement](img/ACE.png)

[Start your ACE journey now](https://www.training.arista.com/){ .md-button .md-button--primary target="_blank" }

---



---
## *Your Southwest Regional Team is Here to Support Your Success.* 

![Image Placement](img/Arista_Banner.png)


---
<div style="background-color: #f8f9fa; border-left: 5px solid #004a99; padding: 20px; margin-top: 30px;">
  <h3 style="color: #004a99; margin-top: 0;">Let's Connect</h3>
  <p>Thanks for reading! Your local Arista team is here to help you navigate your evolving network needs. Reach out anytime to southwest@arista.com for more information or technical guidance. Until next month—stay connected!</p>
  <a href="mailto:southwest@arista.com" class="md-button md-button--primary">Contact Your Local Team</a>
</div>
