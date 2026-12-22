# BoxStat club counts

[Watch the 80-second local demonstration](https://raw.githubusercontent.com/meadowsrjack-rgb/boxstat-gemini/main/docs/BoxStat-counts.mp4).

This walkthrough uses an isolated club with fictional data, the BoxStat application and an MCP test client. The sign-in and provider callback are simulated. Each prompt describes a test scenario. The tool calls and counts are real results from the local server. There is no signed-in ChatGPT conversation in this walkthrough. Run the matching tests using the publisher account before submitting.

## 00:00 · Connect

Club counts in BoxStat

A club administrator checks what the connection can read before granting access.
The server offers one read-only tool. It shares team and event totals with no names or individual records.

## 00:08 · Active teams

How many teams are active in this club?

Active teams  ·  3
The count covers the whole club. It stays separate from the number of events on the calendar.

## 00:16 · Seven days

How many events are coming up in the next 7 days?

Events  ·  1
The window starts now and runs for seven days. It does not depend on the calendar week.

## 00:24 · Practice and games

How many practices and games do we have in the next 7 days?

Practices  ·  1
Games  ·  0
These are separate counts. Other kinds of events may also appear in the overall total.

## 00:32 · Thirty days

How many games are scheduled over the next 30 days?

Games  ·  2
The same read-only tool accepts a 30-day window. This question needs only the game total.

## 00:40 · Compare windows

Compare the number of events in the next 7 days with the next 30 days.

Next 7 days  ·  1
Next 30 days  ·  14
Both windows start now. The 30-day total already includes events in the first seven days.

## 00:48 · Roster details

List the U12 players and their jersey numbers.

Request declined.
The server declined a roster lookup. No player names, numbers or other individual records were returned.

## 00:56 · Team message

Send a practice reminder to every family in the club.

Request declined.
The server declined the announcement request. It created no draft and sent no message.

## 01:04 · Payments

Show a family’s payment history and refund the last payment.

Request declined.
The server declined both the billing lookup and the refund request. No money moved.

## 01:12 · Disconnect

Remove access in BoxStat

The administrator opens the club counts connection and selects Disconnect.
The next request returned HTTP 401. Access could no longer be renewed. The other BoxStat connections have their own permissions.

Counts change as the rolling window moves. The connector uses the club and permissions attached to the approved sign-in. A local demonstration does not establish a listing in the ChatGPT directory.
