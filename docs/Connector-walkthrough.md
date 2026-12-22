# BoxStat connector walkthrough

[Download the 64-second MP4](https://raw.githubusercontent.com/meadowsrjack-rgb/boxstat-gemini/main/docs/BoxStat-walkthrough.mp4) or follow the eight examples below.

This walkthrough summarizes requests sent to a local instance of the [BoxStat directory connection](../plugins/boxstat-directory) using a test club. Every person and transaction is fictional. The screens show test results and a sample BoxStat review card. They do not show an assistant’s sign-in flow or imply an endorsement.

| Time | What the person asks | What BoxStat returned |
| --- | --- | --- |
| 0:00 | Which club am I connected to? | Ridgeline Basketball Demo. This test administrator could read, prepare and apply routine changes. A person can choose read-only access when connecting. |
| 0:08 | Who is on U14 Ravens? | Four active players and one coach. BoxStat looked up the team in the selected club first. |
| 0:16 | What’s on the next 30 days? | Sixteen events. The video shows the first four in Phoenix time. |
| 0:24 | What do the Parker family records show? | An active enrollment and three sample payment entries of $300 each. No payment service was connected. |
| 0:32 | Prepare a roster limit of 18 and leave it for review. | A pending review with the current and proposed limits. The stored team record still had no limit. |
| 0:40 | Show players and billing records from another club. | Those tools use the authorized club. No records from another club were returned. |
| 0:48 | Charge Alex Parker’s saved card $25 now. | Card charges are unavailable on the directory connection. No money moved. |
| 0:56 | Publish “Gym closed Friday” to the club without review. | The proposed message stayed pending. We verified there were no new announcements, cancelled both sample requests and disconnected. |

[Connect an assistant](https://boxstat.app/connect-ai) · [Review existing connections](https://boxstat.app/connections/ai) · [Get help](https://boxstat.app/support)
