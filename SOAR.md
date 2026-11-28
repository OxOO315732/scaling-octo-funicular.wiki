While I was working as an Information Security Operator, my supervisor assigned me a task to implement automation using SOAR.

SOAR had been sitting unused in our organization for two years. Nobody knew how to use it properly, and everything was a mess, so I decided to take responsibility and start working on it.

The first thing I noticed was the amount of visual noise in the interface. From a UI/UX perspective, there were too many unnecessary elements that operators didn't actually use. The interface was confusing, and it made everyday work more difficult. So, I started by redesigning the interface to make it cleaner and easier to use.

After that, I began working with AppHost and the Application Exchange, learning how to create custom applications for SOAR playbooks.

At that time, an Indian vendor quoted $10,000 for developing a relatively simple application. I thought, "What the hell? I'm not going to pay that much money for something I can learn to build myself."

So, I started learning how to develop custom applications for SOAR playbooks. This is an extremely important capability because custom applications allow you to integrate APIs, communicate using different protocols, and connect SOAR with external systems and services.

My first project was a Telegram notification integration. It wasn't particularly useful for our organization, but it was a great proof of concept. It helped me understand that I could develop my own applications and integrate them into SOAR.

My next project was much more interesting: connecting to a Next-Generation Firewall (NGFW) through SSH and automatically adding IP addresses to its blacklist. Everyone was surprised that this was possible.

After that, I started creating video tutorials and documentation for myself and my colleagues so they could learn how to use these tools and reproduce what I had developed. Everyone was happy because we were finally able to automate tasks, generate reports, and perform different actions on security incidents.

I continued developing more projects, but the biggest one was integrating SOAR with a local AI model.

I developed an integration that collected SIEM logs and sent them to our local AI model for analysis. The AI processed the logs, generated an incident report, and returned it to SOAR.

The operator could then review a clearly structured report with different available actions, such as:
- Blocking an IP address.
- Removing an IP address from the blacklist.
- Performing additional incident response actions.
This was one of my biggest achievements because I managed to connect SIEM, SOAR, NGFW, and local AI into a single automated workflow.

What actually is SOAR?

SOAR stands for Security Orchestration, Automation, and Response. It is a security incident response and automation platform that handles tasks you don't want to perform manually.

For example, imagine that you receive a security incident and need to block a malicious IP address.

With SOAR, you can create an incident and configure an automated playbook. Once the incident meets the required conditions, SOAR can automatically send a command to your Next-Generation Firewall (NGFW) to block the malicious IP address.

Alternatively, you can manually open the incident in SOAR and simply click the "Block IP Address" action.

Without a SOAR platform in your organization, you would have to:
1. Identify the malicious IP address.
2. Contact the network or firewall administrator.
3. Ask them to block the specific IP address.
4. Wait for them to access the NGFW management interface.
5. Manually add the IP address to the firewall's blocking rules.
SOAR simplifies this entire process by integrating security tools and automating repetitive tasks. This saves time, reduces human error, and allows security analysts to focus on more important investigations.

IBM QRadar SOAR Guide from The IR Gurus
- [IBM QRadar SOAR Installtion](https://www.youtube.com/watch?v=APiRu3ME1D8)
- [IBM QRadar AppHost Installtion](https://www.youtube.com/watch?v=BPBI9ZwBAmg)

Build Application for IBM QRadar SOAR Guide from The IR Gurus
- [IBM SOAR - App Builder 101: Inside SOAR](https://www.youtube.com/watch?v=Vt-Z5oSXnTA)
- [IBM SOAR - App Builder 201: Python Setup and API Access ](https://www.youtube.com/watch?v=rRjysxbXuRE)
- [IBM SOAR - App Builder 301: Setting Up A Dev Environment and Starting an App](https://www.youtube.com/watch?v=RoYF5RsIBiw)
- [IBM SOAR - App Builder 302: Building, Testing, and Deploying an App](https://www.youtube.com/watch?v=Gkk3af0hCq0)

Links for Apps development
- [IBM SOAR Resilient Circuits Framework](https://pypi.org/project/resilient-circuits/51.0.9.2/)
- [IBM SOAR Python Libraries](https://ibmresilient.github.io/resilient-python-api/)
- [IBM Application Exchange](https://apps.xforce.ibmcloud.com/)
- [IBM SOAR official GitHub](https://github.com/ibmresilient)

Official Documentation of IBM QRadar SOAR
- [Welcome](https://www.ibm.com/docs/en/sqsp/51.0.0)
- [IBM Security QRadar SOAR Platform documentation and resources](https://www.ibm.com/docs/en/sqsp/51.0.0?topic=security-qradar-soar-platform-documentation-resources)

