PRIVACY POLICY
Last updated: July 6, 2026
We are pro-privacy. vAIdeo.bot collects absolutely no information about you. None. This policy exists to tell you exactly what that means and to document the narrow cases where third-party infrastructure is involved.

1. LOCAL-FIRST DESIGN
vAIdeo.bot is designed to run entirely on your local machine. All audio generation, voice processing, mixing, and file management happens locally. No audio, text prompts, generated content, usage data, or identifying information is transmitted to us or any server we operate. We have no server that receives your data because we designed it that way deliberately.

2. DATA WE DO NOT COLLECT
We do not collect:

Your audio files or generated content
Your text prompts or lyrics
Your voice recordings or training data
Usage analytics or telemetry of any kind
Crash reports or diagnostic data
Device identifiers, IP addresses, or location data
Cookies or tracking identifiers of any kind
Anything else

There is no database of users. There is no user account system. There is no analytics dashboard. We do not know who you are and we have built the Software so that we cannot know.

3. DATA STORED LOCALLY
The Software stores the following data on your machine only. It does not leave your machine unless you choose to share the files yourself:

Your preferences and settings (via local application storage)
Creator identity fields you enter (name, email, URL) for C2PA signing
Generated audio files and metadata sidecars in your Documents folder
AI model files in the application directory


4. C2PA CONTENT CREDENTIALS
When C2PA signing is enabled, creator identity fields you provide (name, email, URL) are embedded in the cryptographic signature attached to your output files. This information becomes part of the file itself and will be visible to anyone who inspects the C2PA manifest. You control what identity information you enter. You may leave those fields blank or use a pseudonym. We do not receive or store this information.

5. UPDATES
The Software receives updates through the channels described below. In all cases we receive only what is described here and nothing more.
GitHub
The Software checks for updates by requesting a public release page from GitHub; this request carries no account, license, or identifying data beyond your IP address, which GitHub processes under its own privacy policy as part of serving any web request. If you obtain updates or components via GitHub, GitHub's privacy policy governs their platform. We do not receive identifying information about you in connection with accessing public GitHub releases or repositories. If you file a support issue or pull request on GitHub, we receive your GitHub username and the content of your submission. We use that solely to respond. We do not cross-reference GitHub identities with any other data.
Model and runtime downloads
During first-time setup and optional model installs, model and runtime files are downloaded from our content-delivery network at hf.vaideo.bot, served by Cloudflare R2. To deliver a file, Cloudflare processes your IP address and the name of the file requested; we operate this only to make downloads fast and do not use it to profile, track, or identify you. If the CDN is unavailable, the Software falls back to the same files hosted anonymously on Hugging Face (huggingface.co). In all cases the download is anonymous — no account, license, audio, video, images, prompts, or generated content is transmitted. Cloudflare's and Hugging Face's own privacy policies govern their platforms.

6. LICENSE ACTIVATION AND PURCHASES
When you purchase vAIdeo.bot, the purchase is processed by our e-commerce provider, LemonSqueezy (Lemon Squeezy, LLC), acting as merchant of record and as the data controller for your purchase. The name, email, and payment details you enter at checkout are held by LemonSqueezy under their privacy policy; we do not receive or store your payment details.

To run a licensed copy, the Software must activate. Activation transmits your license key and a machine identifier (a value identifying your machine) to enforce the license terms and detect abuse such as unauthorized sharing of your license (see the EULA, Section 1). From this, we retain only your order ID and your machine identifier, used solely for license enforcement. We do not retain your name, email, or payment information, and no audio, video, images, prompts, projects, or generated content is transmitted at any point. After activation, normal use of the Software is offline and does not contact the licensing service.

7. SUPPORT
We provide community support via a Discord server. We do not log Discord conversations, do not retain transcripts of support interactions, and do not use Discord to collect data about you. Discord's own privacy policy governs the Discord platform. You are not required to use your real name or provide identifying information to participate.
We also provide support via a GitHub issue tracker. If you file a support ticket there, we receive your GitHub username and the content of your submission. We use that solely to respond to your request. GitHub's own privacy policy governs the GitHub platform.
If you contact us by email at info@vaideo.bot, we receive only what you send and use it solely to respond to you.

8. THIRD-PARTY SERVICES
During normal use the Software communicates only between its components running on your local machine, specifically between the application and its local backend on localhost — including the optional on-device Prompt Enhancer, which runs a local AI inference server on 127.0.0.1 (loopback) that your prompts never leave. No network requests are made to external services during image, video, or audio generation, mixing, voice processing, prompt enhancement, or file management.

During first-time setup, the Software downloads AI model files from HuggingFace (huggingface.co). HuggingFace may log your IP address and the names of the models downloaded as part of their standard server operations. No personal information, audio, prompts, or generated content is transmitted during this process. This is the only time the Software communicates with an external server.

9. CHILDREN
The Software is not directed at children under 16 (or the applicable age of digital consent in your jurisdiction). We do not knowingly collect information from children. Because we collect no information from anyone, this is largely a structural guarantee rather than a policy promise.

10. YOUR RIGHTS
Because we collect no personal data, there is no data to access, correct, export, or delete. If you believe we hold any data about you in error, contact info@vaideo.bot and we will investigate and respond.
Users in the European Economic Area, United Kingdom, and other jurisdictions with data protection law retain all statutory rights under those laws. Our position is that those rights are satisfied structurally by our no-collection design, but we will respond to any formal request.

11. CHANGES TO THIS POLICY
If we change this policy in a way that involves collecting data we do not currently collect, we will notify you through the Software before the change takes effect and obtain your consent where required by law. Routine clarifications will be distributed with Software updates and noted in the changelog.

12. CONTACT
info@vaideo.bot
