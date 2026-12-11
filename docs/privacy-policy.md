# Privacy policy

Last updated: 2026-12-11 · Draft, not yet in effect

<!--
Before publishing, legal review must confirm the INPDP declaration and transfer authorisation (see ADR 0002, Consequences).
-->

Dalanda is a community project building a language model for Tunisian Arabic (Derja). On the Dalanda website you can try a Derja chat demo and help the project by sharing links to datasets. This policy explains what personal data the site collects, why, how long we keep it, and what you can do about it. It also covers people whose content may appear in datasets that contributors link to.

## Who is responsible

The service is run by Seneca Innovation Center ("we", "us"), which is the data controller:

Seneca Innovation Center
5bis Rue Dag Hammarskjoeld, El Menzah 5
Ariana 2091, Tunisia

Contact: [dalanda@seneca.center](mailto:dalanda@seneca.center)

## What we collect

| Data                                                                       | Where it comes from                                                                                                                                                                                                                                                                                                                                                                                                                 | Why we need it                                                                                                                                   |
| -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Email address, your name if you give one, and sign-in details              | You, when you create an account. Your name is optional when you sign up with an email address. If you choose "Continue with Google", Google also sends Clerk your name and profile picture. Handled by our sign-in provider, Clerk.                                                                                                                                                                                                 | To create and secure your account and let you sign in.                                                                                           |
| Sign-in cookies, and the IP address and device information of each sign-in | Your browser, when you sign in. Set and stored by Clerk.                                                                                                                                                                                                                                                                                                                                                                            | To keep you signed in, and to protect your account from misuse.                                                                                  |
| Account ID                                                                 | Created by Clerk when you sign up.                                                                                                                                                                                                                                                                                                                                                                                                  | To link your chats and submissions to your account.                                                                                              |
| Your chats                                                                 | You, when you use the chat: your messages and the answers you get.                                                                                                                                                                                                                                                                                                                                                                  | To answer you, and to show you your chat history. Used for training only if you opt in (see below).                                              |
| Usage records                                                              | Our servers, when you chat. Number of chats and messages, message length, model used, and cost. Never the text of a message.                                                                                                                                                                                                                                                                                                        | To apply the free-use limits and keep the demo's costs under control.                                                                            |
| Your training choice                                                       | You, if you opt in to letting your chats help train Dalanda.                                                                                                                                                                                                                                                                                                                                                                        | To know whether we may use your chats for training, and since when.                                                                              |
| Your submissions                                                           | You, when you share a dataset: the link, the type of source, how it is written, optionally its name, a short description, what kind of text it holds, its licence and where it comes from, whether the link may be shown publicly, and whether you want to be credited.                                                                                                                                                             | So maintainers can review the dataset, and so accepted sources can be listed with their licence and origin.                                      |
| Display name (optional)                                                    | Your account's name: the one you gave when you signed up or added to your profile later, or your Google name if you signed in with Google. Shown only if you tick "Credit me in the public list" when you share a dataset. If your account has no name, you cannot ask for credit until you add one.                                                                                                                                | To credit you publicly. We never publish your email address.                                                                                     |
| Your language choice                                                       | You, when you pick the site language.                                                                                                                                                                                                                                                                                                                                                                                               | Kept in a cookie so the site shows your language (see below), and saved with each dataset you share so maintainers know which language you used. |
| IP address                                                                 | Your device, on every request.                                                                                                                                                                                                                                                                                                                                                                                                      | To stop abuse through rate limiting. We do not store it as-is (see below).                                                                       |
| Basic technical records                                                    | Our servers. Request time, page or endpoint, status code, response time, error type, account ID.                                                                                                                                                                                                                                                                                                                                    | To keep the service running and fix bugs.                                                                                                        |
| Site usage statistics                                                      | Your browser, through Google Analytics, on each page you open: the page address and title, the page you came from, your browser, device type, screen size and language, your approximate location (city or region, worked out from your IP address), clicks on links that leave the site, how far you scroll, and a random ID kept in a cookie. Never the text of your chats or submissions, your email address or your account ID. | To count visits and see which pages are used, so we can improve the site.                                                                        |

The sign-in cookies are needed for the site to work. We also set one cookie of our own, `dalanda_lang`, which remembers your language for one year and holds only the language code. We also use Google Analytics to measure how the site is used (see the table above). It sets two cookies, `_ga` and one named `_ga_` followed by an ID, which hold a random ID so that visits from the same browser can be counted together. They last up to 2 years. We do not use advertising trackers: Google's advertising features and Google signals are turned off. We do not sell or rent personal data. You can block these cookies in your browser, or install [Google's opt-out add-on](https://tools.google.com/dlpage/gaoptout); the site works the same either way.

## The chat

The chat is a demo. Its answers come from third-party AI models that we tested for Derja, not from a Dalanda model. To get an answer, the text of your messages is sent to the model provider through FreeLLM API (see "Who else processes your data"). Please do not type sensitive personal information, such as health details, passwords, or other people's contact details, into the chat.

We store your chats so you can see your history. Messages about self-harm, distress or abuse get a fixed, caring reply instead of a model answer; to do that, each message is checked automatically by our own systems, and nothing extra is stored about it. Messages flagged by this check are never used for training.

### Training is opt-in

Your chats are used to help train Dalanda only if you opt in. You can opt out at any time. After you opt out, your chats are no longer used for new training. Chats that were already used to train a model cannot be removed from that model, but they are excluded from future versions. Chats are never published.

## What happens to the links you submit

We store the link and the details you give us so maintainers can review it. When you submit, we may check once that the link works. We do not download or copy the dataset at that point.

You can share links to public or private datasets, as long as you are allowed to share them. By sharing a link, you give the project the right to access and use the dataset, as its licence allows. Do not put passwords or access tokens inside a link.

If a maintainer accepts the source, its record (name, description, licence, and provenance) becomes part of the project's public list of data sources. The link itself is shown only if you allowed it; otherwise the record is listed without it. Only after acceptance may the project use the data to build Dalanda.

### Credit in the public list

Credit needs a name on your account. If your account has none, the "Credit me in the public list" box is not available until you add a name to your profile. If you tick it when you share a dataset, your account's display name is shown next to the sources you shared in the [public source registry](https://github.com/seneca-innovation-center/dalanda/blob/main/registry/sources.md). The registry is a file in a public Git repository. When you delete your account or ask us to remove your name, we remove it from the current registry within 24 hours. Earlier versions of the file stay in the repository's history, and copies made by others (for example forks) are outside our control. If you do not want that, leave the box unticked.

## How we handle IP addresses

Before your IP address is used for anything, we run it through a one-way keyed hash. The key changes every 24 hours and the old key is deleted, so after that nobody, including us, can turn the hash back into your IP address or link it to your activity on another day. The hash is kept only as long as the rate limit it belongs to, and never longer than 24 hours.

Clerk sees and stores the IP address of each sign-in, as described in [Clerk's privacy policy](https://clerk.com/legal/privacy).

Google Analytics receives your IP address with each page view and uses it only to work out your approximate location; Google does not log or store it. See [how Google Analytics handles IP addresses](https://support.google.com/analytics/answer/12017362).

## What we do not log

Our application logs never contain the text of your chat messages, the text you write in a submission, the full link you submit (only its domain, such as `huggingface.co`), your raw IP address, or your email address.

## How long we keep data

| Data                                        | How long                                                                                                                                                                                               |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Chats and usage records                     | Until you delete your account. Deleted within 24 hours of account deletion.                                                                                                                            |
| Your training choice                        | Until you delete your account.                                                                                                                                                                         |
| Submissions waiting for review              | Until a maintainer reviews them. You can withdraw one at any time.                                                                                                                                     |
| Rejected or withdrawn submissions           | Deleted automatically 30 days after the decision or withdrawal.                                                                                                                                        |
| Accepted sources                            | Kept in the public list while the project uses that source.                                                                                                                                            |
| The link between you and an accepted source | Until you delete your account or ask us to remove it.                                                                                                                                                  |
| Account (email, account ID)                 | Until you delete your account. Within 24 hours of deletion, we delete your chats, your pending, rejected and withdrawn submissions, and remove your display name and account from any accepted source. |
| Hashed IP addresses                         | Only for the length of the rate-limit window, never more than 24 hours.                                                                                                                                |
| Technical logs                              | 14 days.                                                                                                                                                                                               |
| Site usage statistics                       | 2 months in Google Analytics, then deleted. The `_ga` cookies last up to 2 years in your browser unless you delete them.                                                                               |
| Backups                                     | Backups roll off within 30 days. Data deleted from the live service can stay in a backup for up to 30 more days, so it is fully gone within 60 days at most.                                           |

## If you appear in a linked dataset

Datasets that contributors link to may include posts or other content written by people who never used this site. We reject sources that clearly contain sensitive personal data, such as health information, religious or political views, private messages, or contact details.

If you think a source we use contains content about you, or content you wrote, email [dalanda@seneca.center](mailto:dalanda@seneca.center) with the source and what you want us to do. Some sources are listed without their link, at the contributor's request; you can name those by their name or description in the [public source registry](https://github.com/seneca-innovation-center/dalanda/blob/main/registry/sources.md). We will reply within 30 days. If we agree, we stop using that content in future work and update or remove the source record.

Content that was already used to train a model cannot be removed from that model. It will be excluded from future versions.

## Who else processes your data

We run the website, the API and the database ourselves, on a virtual server we rent from Amazon Web Services. We also use a small number of service providers who process data for us under contract:

- **Amazon Web Services** (hosting): runs the server that stores everything the site keeps (account ID, chats, usage records, training choice, language choice, submissions, display name, IP hashes and technical records). AWS provides the machine and the disk; it does not use the data. See [AWS's privacy notice](https://aws.amazon.com/privacy/).
- **Clerk** (authentication): stores your email address, your name if you give one, your profile picture if you sign in with Google, sign-in details, sign-in cookies, and the IP address and device information of each sign-in. See [Clerk's privacy policy](https://clerk.com/legal/privacy).
- **FreeLLM API and the AI model providers it connects to** (chat answers): receive the text of your chat messages to generate answers. The models we use change as we test them; email us for the current list.
- **Google** (site usage statistics): Google Analytics receives the page views and events described in "What we collect", with the random ID from its cookie. We do not send it your account ID, email address or the text of your chats or submissions. See [Google's privacy policy](https://policies.google.com/privacy) and [how Google uses data from sites that use its services](https://policies.google.com/technologies/partner-sites).

We only share personal data beyond this if the law requires it. Accepted source records are public by design, as explained above.

Dalanda is linked to Seneca Circle, the community run by Seneca Innovation Center where members are rewarded for contributing. The Dalanda site does not share your account, chat or submission data with Seneca Circle. If that changes, we will update this policy first.

Your data may be processed outside Tunisia: our server runs in an Amazon Web Services data centre in the United States, Clerk processes data in the United States, Google processes site usage statistics in the United States and other countries, and AI model providers may process chat messages in the United States and other countries.

## Your rights

Depending on where you live (for example under Tunisia's Organic Law No. 2004-63 on personal data protection, or the EU GDPR), you may have the right to:

- see the personal data we hold about you and get a copy;
- correct it;
- delete it (you can withdraw submissions and delete your account yourself on the site);
- withdraw your consent to training at any time;
- object to or restrict how we use it;
- complain to your data protection authority. In Tunisia that is the INPDP (Instance Nationale de Protection des Données Personnelles).

To use any of these rights, email [dalanda@seneca.center](mailto:dalanda@seneca.center). We will reply within 30 days.

## Legal basis

Where the law asks for one, we rely on:

- **Contract**, to run your account, answer your chats, show your chat history, and handle the submissions you send.
- **Consent**, to use your chats for training. You can withdraw it at any time.
- **Legitimate interest** for three things: keeping the service secure, working and affordable (sign-in cookies, IP hashes, usage records and technical logs), and understanding how the site is used so we can improve it (site usage statistics); publishing accepted source records so the project's data is traceable; and using datasets to build an open language model for Derja.

## Children

Dalanda is not for anyone under 16. If you believe someone under 16 has given us personal data, contact us and we will delete it.

## Security

Traffic is encrypted in transit. Access to production data is limited to the people who run the service. No system is perfectly secure; if we learn of a breach affecting your data, we will tell you and the relevant authority as the law requires. To report a security problem, see [SECURITY.md](../SECURITY.md).

## Changes

We publish changes to this policy in the [public repository](https://github.com/seneca-innovation-center/dalanda/commits/main/docs/privacy-policy.md), so every version and change is visible, and update the date at the top. For material changes, we will also tell signed-in users at least 14 days before the change takes effect.

## Contact

[dalanda@seneca.center](mailto:dalanda@seneca.center)
