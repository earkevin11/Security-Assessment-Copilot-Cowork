# Security-Assessment-Copilot-Cowork

Goal: Conduct a thorough security assessment and identify risks of Copilot Cowork and provide recommendations to secure the solution before an Enterprise decides to implement the AI tool in their Enterprise Environment for users to use. 


## What models do Copilot Cowork use?
Cowork can use Anthropic Claude models as a subprocessor for most reasoning, drafting, and tool-using work. It also uses ChatGPT Images 2.0 for image generation.
1. Claude Sonnet 5
2. Claude Opus 4.8
3. GPT 5.5 (Frontier)
4. Claude Fable 5 (Preview) (Disabled by default and requires Data Retention, meaning Anthropic, the model provider for Microsoft keeps your data. When you select a model that requires data retention, your prompts and responses for that model are retained by the model provider rather than following Cowork's default no-retention posture.

## Does the data we enter in Copilot using Microsoft models and Anthropic models ever leave Microsoft?
- By default, no. AI models for Microsoft 365 Copilot to use that are hosted and operated by Microsoft. These models are governed by the same contractual and data protection commitments already in place, including that no data leaves Microsoft.
- https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/cowork-faq#does-cowork-connect-to-external-models-for-processing

## Are all of Anthropic models subject to Microsoft's enterprise data protection standards?
- No. As a subprocessor, Anthropic operates with Microsoft oversight through contractual safeguards and appropriate technical and organizational measures. **Unless** models are labeled "Preview models with Data Retention," the Microsoft Product Terms and Microsoft Data Protection Addendum (DPA) apply to use of Anthropic models through Microsoft's enterprise Online Services. Such use is also covered under our Enterprise Data Protection. https://learn.microsoft.com/en-us/microsoft-365/copilot/enterprise-data-protection


### What can Cowork access what permissions does Cowork have?
- Cowork inherits the users permissions, so it can access only the files and emails the users can already access. If a user doesn't have access to a file or email, Cowork can't access it either. When a referenced file or email has a sensitivity label, Cowork shows that label and displays the highest sensitivity label for the session.

## Can Cowork act automatically when something happens?
Yes. In addition to scheduled prompts, you can set up event-driven tasks that run when a matching email arrives or when a Teams message is posted, including when you're @mentioned. Describe what to watch for in your message, and Cowork proposes the automation for you to review and confirm. 
Important: By default, event-driven tasks prepare actions for your approval rather than acting on their own, and each task runs with your permissions. 

## Can an administrator disable Cowork?
Yes. Administrators can manage access to Cowork through the Microsoft 365 admin center:

Disable for specific users: Add users to a security group configured to exclude them from the Copilot experience.
Control deployment: In the Microsoft 365 Apps admin center, administrators can disable automatic installation of the Microsoft 365 Copilot app or manage distribution through Microsoft Intune, Configuration Manager, or Group Policy.
Manage availability: Administrators can manage availability for users in their organization through the Copilot settings in the admin center.
Turn off individual models: Administrators can disable models, including Anthropic models, for their organization in the Microsoft 365 admin center under Copilot settings.
