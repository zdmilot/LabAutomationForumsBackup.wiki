# Slack Integration Library in Venus

- **Topic URL:** https://labautomation.io/t/slack-integration-library-in-venus/3580
- **Topic ID:** 3580
- **Total Posts:** 30

---

## [Question #1] Will Turman (@WillTurman)
*Posted: 2024-05-07T00:29:53.962Z*

Hi Everyone,

I’ve put together a functional initial version of a Slack integration library for Hamilton Venus that leverages the Slack API and a (hopefully elegant) set of functions to post messages and upload files to a Slack deployment.

My thinking here is that

- Slack is a nearly ubiquitous user interface for communication and messaging.
- Slack is where users are already looking for and expecting timely and relevant updates in their daily work.
- Slack provides user interaction mechanisms that blow a notification channel like text or email out of the water.

1. [Message templates](https://slack.com/blog/collaboration/designing-and-formatting-messages-in-slack)
2. Service and Support Integrations (i.e. [Jira](https://support.atlassian.com/jira-software-cloud/docs/use-jira-cloud-for-slack/))
3. [File Systems](https://slack.com/document-sharing)
4. Searchability
5. Persistence
6. [Custom User Interactions](https://api.slack.com/interactivity/handling)
7. Flexible channel architecture adaptable to single instrument or massive automation deployments.

Essentially if you can follow [this guide to deploy a Slack app](https://api.slack.com/tutorials/tracks/getting-a-token) with fairly minimal scopes that allow for posting and enumerating users and channels you’ll be all set to begin sending messages to your Slack deployment.

I’m at the point to need feedback if anyone wants and opportunity to give it a shot and provide feedback with the caveat that it’s in late-ish stage development and needs some documentation and TLC to finalize for production.

For anyone thinking “who the heck is this random?” I wrote or supported a few tools that you may be familiar with while developing custom automation projects working at Hamilton a handful of years ago for sending HTTP requests, parsing XML, generating random numbers, working with time… etc. I’m aiming to get this to a production quality implementation thinking that saving the 5 minutes it takes for a user to notice an error email or replenish tips, or search for a trace file multiplied by the hundreds of companies that use Hamilton liquid handlers and Slack is a piece of software that provides value and *needs to work*.

Feel free to respond here or shoot me an email to the address in my profile if you’re interested in testing this out.

Cheers,

Will

[![Screenshot 2024-05-06 at 7.52.38 PM](images/3580_001_a07b439094521dd0dc87e3c82142e1ae512bad4a_2_418x500.png)

Screenshot 2024-05-06 at 7.52.38 PM462×552 121 KB](images/3580_001_a07b439094521dd0dc87e3c82142e1ae512bad4a_2_418x500.png "Screenshot 2024-05-06 at 7.52.38 PM")

  

[![Screenshot 2024-05-06 at 7.53.13 PM](images/3580_002_4e11671d6b575b4d7b37c31c74782e78047f8d7b_2_690x125.png)

Screenshot 2024-05-06 at 7.53.13 PM1348×246 42.2 KB](images/3580_002_4e11671d6b575b4d7b37c31c74782e78047f8d7b_2_690x125.png "Screenshot 2024-05-06 at 7.53.13 PM")

  

[![Screenshot 2024-05-06 at 7.53.35 PM](images/3580_003_aa53ca2fbe2d807489fe07dace2c158aa658f755_2_690x319.png)

Screenshot 2024-05-06 at 7.53.35 PM1152×534 45.3 KB](images/3580_003_aa53ca2fbe2d807489fe07dace2c158aa658f755_2_690x319.png "Screenshot 2024-05-06 at 7.53.35 PM")

---

## [Reply #2] Brad  M. (@Brad)
*Posted: 2024-05-07T03:10:37.535Z*

Wow, Will, thanks for sharing!

---

## [Reply #3] Dominik Buchner (@dominik.b)
*Posted: 2024-05-07T12:06:20.037Z*

I love this idea. But I’m missing a download link (or I’m blind)

---

## [Reply #4] Nat (@Nat)
*Posted: 2024-05-09T18:14:29.831Z*

Woah! That sounds amazing! My lab would definitely be down for testing it, especially for notification when a method is finished or an error occurred, etc.

---

## [Reply #5] Amanda Emree (@Madclem1)
*Posted: 2024-05-10T15:28:12.689Z*

I’m interested in testing this out!

---

## [Reply #6] JGolde (@JGolde)
*Posted: 2024-05-10T16:31:04.310Z*

Will, this looks awesome. We would be willing to drop this on our RnD instrumnets to test it out for ya.

---

## [Reply #7] Daniel Leach (@Optimize)
*Posted: 2024-05-10T16:46:09.503Z*

This looks great - definitely interested also  
I have a test instrument if you need help

---

## [Reply #8] Arielle DeMarco (@ArielleDeMarco)
*Posted: 2024-05-10T17:33:22.741Z*

Fantastic! Also interested/excited to test this out!

---

## [Reply #9] Will Turman (@WillTurman)
*Posted: 2024-05-10T19:00:41.752Z*

Ok - whoa. I’m going to get this packaged up and ready for distribution in the coming days.

If there is a use case you have in mind or that you’re curious is supported I’m all ears.

Cheers!

---

## [Reply #10] Will Turman (@WillTurman)
*Posted: 2024-05-10T19:23:42.653Z*

I wanted to sort of gauge interest here before releasing something into the wild. There’s certainly enough to justify polishing things up a bit to feel good about getting into more hands, writing an implementation guide, and fleshing out some real-world use case demonstration methods that hopefully go a ways towards allowing us to focus on robustness and features instead of troubleshooting deployment ![:slight_smile:](https://labautomation.io/images/emoji/twitter/slight_smile.png?v=12 ":slight_smile:")

I’m going to get to work and will update here in the coming days.

---

## [Reply #11] Brad  M. (@Brad)
*Posted: 2024-05-12T00:55:08.422Z*

I’m super stoked!!!

---

## [Reply #12] Galen Miller (@galen.w.miller)
*Posted: 2024-05-17T19:24:29.299Z*

This sounds awesome! I would be willing to test it as well.

---

## [Reply #13] ofer rahat (@ofer)
*Posted: 2024-07-17T14:57:49.156Z*

Is this ready?  
I worked on something similar, using Elasticsearch, and thinking maybe to release it. It allows for archiving all log into the cloud / locally deployed server.

---

## [Reply #14] Gareth Price (@Gareth)
*Posted: 2024-07-18T08:37:56.389Z*

Regardless whether the slack library is ready, please do release this! I’m also happy to test this if you need too.

---

## [Reply #15] ofer rahat (@ofer)
*Posted: 2024-07-18T15:06:42.701Z*

I’d like to have a few beta users before I release. Would you like to get early access to the code - before I release?

---

## [Reply #16] Gareth Price (@Gareth)
*Posted: 2024-07-18T15:44:57.515Z*

Yes please!

---

## [Reply #17] Daniel Leach (@Optimize)
*Posted: 2024-07-18T17:19:35.081Z*

yes please

---

## [Reply #18] Brad  M. (@Brad)
*Posted: 2024-07-19T20:18:11.078Z*

Yes please!

---

## [Reply #19] Ashley (@ashleybasco_JSat)
*Posted: 2024-07-20T00:19:32.290Z*

How cool! I’m interested!

---

## [Reply #20] ofer rahat (@ofer)
*Posted: 2024-07-21T13:21:17.078Z*

Hi,

While the project is not ready for public release, I’m happy to share it with individuals - please concat me [leofer@gmail.com](mailto:leofer@gmail.com) for further details.

---

## [Reply #21] JGolde (@JGolde)
*Posted: 2024-09-12T21:43:05.119Z*

Hi Will, Just checking back in on this to see if you have anything to test out?

---

## [Reply #22] ofer rahat (@ofer)
*Posted: 2024-09-13T07:40:57.058Z*

Would love to get more feedback on those two:

![](images/3580_001_2651_2.png)
[Elevate Your Workflow with Our New Slack API Tools](https://labautomation.io/t/elevate-your-workflow-with-our-new-slack-api-tools/4205) [Hamilton (Venus)](/c/hamilton-venus/7)

> Hello everyone,
> Following a few discussions, I’m excited to release two new versions of our Slack interface, along with details about a third option. The Slack API is a haven for software engineers, offering a slick interface that greatly facilitates integration. For a deeper insight into its synergies with Python, check out this informative article: [Python and Slack: A Natural Match](https://towardsdatascience.com/python-and-slack-a-natural-match-60b136883d4d). Slack is widely adopted in large corporations, where it serves not only as a repository for corporate know-how …

![](images/3580_002_2651_2.png)
[Introducing the Robotnetwork Project: slack integration using HSLHttp and a python based relay server](https://labautomation.io/t/introducing-the-robotnetwork-project-slack-integration-using-hslhttp-and-a-python-based-relay-server/4394) [Hamilton (Venus)](/c/hamilton-venus/7)

> Robotnetwork
> This is my third repository release aimed at facilitating Slack instant messaging integration with VENUS, this time using a relay server.
> Why a Relay Server?
> The direct approach initially seemed straightforward but encountered challenges within the VENUS HTTP library (see [here](https://labautomation.io/t/venus-6-upgrade-httprequest-error-could-not-create-ssl-tls-secure-channel/3850/5)). Implementing a relay server allowed me to overcome these hurdles. Additionally, the relay server improves our security framework by centralizing the management of sensitive communications. For example: 1. s…

In this thread or privately

best,  
Ofer Rahat, Ph.D.  
Data Scientist  
[leofer@gmail.com](mailto:leofer@gmail.com)

---

## [Reply #23] Will Turman (@WillTurman)
*Posted: 2024-10-04T03:40:48.488Z*

Hey Justin,

I took a few months off to reset and am getting back into bringing this to a production quality integration. It’s close - I’m working on some of the less fun parts of development like writing a help file, putting together an installer, and testing on multiple common versions of Venus.

I’d be happy to give you a demo if you have half an hour one of these days.

Cheers,

Will

---

## [Reply #24] Sean (@sm513)
*Posted: 2024-12-18T21:54:59.188Z*

Hi Will, have you released this library? I am interested

---

## [Reply #25] Allen Yun (@yhs.allen)
*Posted: 2024-12-18T22:47:10.031Z*

Just wanted to let everyone here know that even without a dedicated Slack library on Venus, if your end goal is to send messages to certain channels on Slack and notify users when a protocol is complete or when a pause point has been reached, etc then all you need is the HSLHttp library to send POST requests to Slack.

Instructions below:

1. Create an API Application in Slack ([Slack API: Applications | Slack](https://api.slack.com/apps)). Below I created a bot for my organization named Hamilton STAR  
   ![image](images/3580_001_0674bac5e95ec7962383563c8701b24ca30a98a2.png)
2. Navigate to ‘Incoming Webhooks’  

   [![image](images/3580_002_0588b5089949ed50bb4b5fc5fdad478b3dbee5b7_2_168x500.png)

   image270×802 33.8 KB](images/3580_002_0588b5089949ed50bb4b5fc5fdad478b3dbee5b7_2_168x500.png "image")
3. Click on “Add New Webhook to Workspace” and create webhook URLs for the channels you want to send Slack notifications to. This is the URL that you will be using in your HTTP POST request (the robot will ‘post’ to this channel through this webhook URL).  
   ![image](images/3580_003_28d9c716ca1b8445a5b29edf80c9e537e0d61305.png)
4. Initialize HSLHttp in Venus and assign a string to your webhook  
   ![image](images/3580_004_f5573a30783055c4ca3b659f4691b9d903697eed.png)
5. Create your message and call the HttpPOST function below.  

   [![image](images/3580_005_04bc34e4ab96d7fdb5bc11c63366db90b0715aea.png)

   image1010×156 12.6 KB](images/3580_005_04bc34e4ab96d7fdb5bc11c63366db90b0715aea.png "image")

     

   [![image](images/3580_006_a53b3d8ff4e973ede7d302d3d557eea5d1c4ac1d_2_690x224.png)

   image844×274 28.2 KB](images/3580_006_a53b3d8ff4e973ede7d302d3d557eea5d1c4ac1d_2_690x224.png "image")

How do you create the content text?  
Through Slack’s block kit builder!  
Link here: [Slack](https://app.slack.com/block-kit-builder)

---

## [Reply #26] Will Turman (@WillTurman)
*Posted: 2024-12-19T20:11:30.254Z*

[@sm513](/u/sm513) - short answer: No, I haven’t released it yet, but plan to next month.

Long answer:  
The code for the library is effectively complete - including file uploads (for trace files, work lists, etc.), Slack notifications by an executable using Hamilton’s default (archaic) error notification mechanism, configurable channel / user / group message destinations, customizable bot image + name per method, and configurable Slack block templates for method milestones (Start, Complete, Progress, Errors).

I’m targeting to launch this for Venus in January 2025 as the initial product of a small start-up that bridges the gap between liquid handlers and modern software applications with tested and testable tools that *just work* and don’t require the implementation, maintenance, and troubleshooting of raw HTTP requests in Venus, although as [@yhs.allen](/u/yhs.allen) demonstrated above, that’s an option.

---

## [Reply #27] Brad  M. (@Brad)
*Posted: 2024-12-23T21:36:01.605Z*

Awesome to hear, [@WillTurman](/u/willturman)! Exciting for the start-up!

---

## [Reply #28] Matt Newsom (@mnewsom)
*Posted: 2025-01-06T20:52:24.651Z*

You can also set up incoming webhooks for Teams if your organization doesn’t use slack.

It’s not too bad to set up if you just want to send start/stop/generic error messages.

---

## [Reply #29] Sean (@sm513)
*Posted: 2025-01-21T20:34:15.135Z*

This is very helpful thank you! I ended up building the key functions in Python with the webclient API and making a wrapper/UI in Venus. I’m sending procedural updates using the wrapper and my SysConfig calls the same program on error

---

## [Reply #30] Will Turman (@WillTurman)
*Posted: 2025-02-24T20:54:55.611Z*

Hi all,

I’ve released a Venus library to integrate your Hamilton robots with Slack.

I essentially built this out to include nearly everything I’d want in a Slack integration from a development, troubleshooting, operations, and fleet visibility perspective and would love to hear what your think.

Sending a basic message to Slack takes three commands:

[![Screenshot 2025-02-13 at 1.04.03 PM](images/3580_001_3f79d073a846f2326efedb950fd50f649a1acefd.png)

Screenshot 2025-02-13 at 1.04.03 PM1012×452 21.6 KB](images/3580_001_3f79d073a846f2326efedb950fd50f649a1acefd.png "Screenshot 2025-02-13 at 1.04.03 PM")

Sending a formatted message takes three commands using the included sub-method template library:

[![Screenshot 2025-02-24 at 11.39.29 AM](images/3580_002_6d872295d56a3175ccaa27174a1e16427c70f069_2_690x176.png)

Screenshot 2025-02-24 at 11.39.29 AM1072×274 19.9 KB](images/3580_002_6d872295d56a3175ccaa27174a1e16427c70f069_2_690x176.png "Screenshot 2025-02-24 at 11.39.29 AM")

[![Screenshot 2025-02-24 at 11.41.46 AM](images/3580_003_f360005d03821cd22b3f991296a581989e2a840b_2_690x250.png)

Screenshot 2025-02-24 at 11.41.46 AM1102×400 45.9 KB](images/3580_003_f360005d03821cd22b3f991296a581989e2a840b_2_690x250.png "Screenshot 2025-02-24 at 11.41.46 AM")

Uploading files directly to channels or linking them and having them unfurled in threads is supported as well:

[![Screenshot 2025-02-24 at 11.42.56 AM](images/3580_004_4e5d0ebdda8fe16f8cb715a46a65c2749bbb7369_2_689x430.png)

Screenshot 2025-02-24 at 11.42.56 AM1344×838 92.8 KB](images/3580_004_4e5d0ebdda8fe16f8cb715a46a65c2749bbb7369_2_689x430.png "Screenshot 2025-02-24 at 11.42.56 AM")

Threaded messages are supported to keep information organized:

[![Screenshot 2025-02-24 at 11.44.41 AM](images/3580_005_d942d0c5b0f09602f77ae047681155369be7650c_2_690x396.png)

Screenshot 2025-02-24 at 11.44.41 AM1232×708 73.5 KB](images/3580_005_d942d0c5b0f09602f77ae047681155369be7650c_2_690x396.png "Screenshot 2025-02-24 at 11.44.41 AM")

An executable to post dynamic content to Slack about those tricky to handle hardware errors (i.e. liquid not found, tip pickup errors) via the Hamilton hardware error reporting mechanism is included out-of-the-box:

[![Screenshot 2025-02-24 at 11.46.19 AM](images/3580_006_e8fc9f165315b3898e7d22561ff61bc206a83e30_2_690x370.png)

Screenshot 2025-02-24 at 11.46.19 AM1830×982 37.3 KB](images/3580_006_e8fc9f165315b3898e7d22561ff61bc206a83e30_2_690x370.png "Screenshot 2025-02-24 at 11.46.19 AM")

Sending messages to channels, users, or group-dms is supported, as is tagging users for high-priority notifications.

There are any number of ways and tools to use to hit Slack’s API to post a message, or integrate notifications from liquid handlers - I’m thinking about this as an integration that enables you to bring timely, relevant information from your automation into a workspace you’re already using using tools you’re familiar with.

![](images/3580_007_29556936ac9ecef5a95355a34fd5784063b453a5.png)
[Liquid and Data](https://www.liquidanddata.io/)

![](images/3580_008_b20ab1de2b582e9ea7456c8d6b5e92eaa16532b9_2_690x460.jpeg)

### [Liquid and Data](https://www.liquidanddata.io/)

Liquid and Data provides simple, powerful, robust software tools for lab automation.

---
