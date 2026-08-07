# Security-Assessment-Copilot-Cowork

Goal: Conduct a thorough security assessment and identify risks of Copilot Cowork and provide recommendations to secure the solution before an Enterprise decides to implement the AI tool in their Enterprise Environment for users to use. 

## What is Cowork?
Cowork helps you carry out tasks across Microsoft 365 using natural language instructions. For example, it can send emails, schedule meetings, create documents, post in Teams, and manage files. Each action that Cowork takes is visible in the conversation. Sensitive actions require your explicit approval before they're executed.

## What are Cowork's capabilities?
Cowork can:

  1. Draft and send emails, reply to messages, and forward messages with attachments through Outlook.
  2. Create and manage calendar events and schedule meetings.
  3. Post messages in Teams channels and chats.
  4. Create Word documents, Excel spreadsheets, PowerPoint presentations, and PDFs.
  5. Search across your organization for files, people, and information.
  6. Browse and manage files in OneDrive and SharePoint.
  7. Process data, generate reports, or automate calculations.
  8. Prepare daily briefings and meeting intelligence summaries.
  9. Draft stakeholder communications.
  10. Conduct deep research across multiple sources and compile comprehensive analysis.
  11. Generate adaptive card responses with structured layouts and data displays.
  12. Generate images for documents, slide decks, and conversations using the ChatGPT Images 2.0 model.
  13. Complete web tasks in the user's local Microsoft Edge browser, using sites the user is already signed in to.
  14. Run scheduled prompts for recurring tasks (daily briefings, weekly reports).
  15. Discover and use custom skills that you or your organization create via OneDrive.
  16. Browse and install verified plugins from the Microsoft 365 App Store to add new skills and connectors.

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
- Not all. As a subprocessor, Anthropic operates with Microsoft oversight through contractual safeguards and appropriate technical and organizational measures. **Unless** models are labeled "Preview models with Data Retention," the Microsoft Product Terms and Microsoft Data Protection Addendum (DPA) apply to use of Anthropic models through Microsoft's enterprise Online Services. Such use is also covered under our Enterprise Data Protection. https://learn.microsoft.com/en-us/microsoft-365/copilot/enterprise-data-protection

## What is the Enterprise Data Protection Standards from Microsoft?
prompts and responses are protected by the same contractual terms and commitments widely trusted by our customers for their emails in Exchange and their files in SharePoint.

We secure your data: We help protect your data with encryption at rest and in transit, rigorous physical security controls, and data isolation between tenants.

Your data is private: We won't use your data except as you instruct. Our commitments to privacy include support for the General Data Protection Regulation (GDPR), the EU Data Boundary[3], ISO/IEC 27018, and our Data Protection Addendum.

Your access controls and policies apply to Copilot: Copilot respects your identity model and permissions, inherits your sensitivity labels, applies your retention policies, supports audit of interactions, and follows your administrative settings. The specific controls and policies will vary depending on the underlying subscription plan.

You're protected against AI security and copyright risks: We help safeguard against AI-focused risks such as harmful content and prompt injections. For content copyright concerns, we provide protected material detection and our Customer Copyright Commitment.

Your data isn't used to train foundation models: Microsoft 365 Copilot Chat uses the user's context to create relevant responses. Microsoft 365 Copilot also uses Microsoft Graph data. Consistent with our other Copilot offers, the prompts, responses, and data accessed through Microsoft Graph aren't used to train foundation models.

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
