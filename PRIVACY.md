# Privacy policy

Last updated December 2, 2026.

Ring Training Log has one user: its operator, who uses it only with the operator's own Oura account. No one else can sign up or connect an account. This policy covers both parts described in the [project overview](README.md): the local viewer and the hosted coaching-round service.

## What is collected

The operator approves access on Oura's sign-in page and can untick any data type there. The application then reads only the operator's own records of the types the operator allowed:

- daily readiness, with its contributors and temperature deviation
- sleep scores and every sleep period, including sleep stages, movement, heart rate, heart rate variability and breathing rate during sleep
- daily activity, including steps, calories, activity levels and MET
- daytime stress and resilience
- blood oxygen (SpO2) during sleep and the breathing disturbance index
- cardiovascular age and VO2 max
- workouts and sessions (such as breathing exercises, meditation and naps)
- heart rate measurements
- bedtime guidance and rest mode periods
- ring battery level and ring configuration (model, size, firmware)
- tags, including any labels and notes the operator entered
- profile information: age, weight, height and biological sex

The application does not request the Oura account's email address, and Oura handles the account password.

## How it is used

**Local viewer.** It displays selected readings on the operator's computer for the dates the operator requests. It holds them in memory and discards them when it closes.

**Coaching-round service.** When the operator creates a new round page in the operator's private Notion workspace, Notion notifies the service. The service then requests the Oura records for the days since the previous round (seven days for the first round) and writes a text summary into that round page, so the operator's own training records include the operator's recovery data.

The records are for the operator's own use. The operator does not sell them or use them for advertising. Once a summary is in the operator's workspace, the operator may use it with other software and services of the operator's choosing, under those services' own terms.

## Where data is kept

- **Railway** hosts the service. Its storage volume holds the Oura sign-in tokens, encrypted, and a short job record for each round (the Notion page ID, date, status and an error type). It does not keep the Oura readings: they are held in memory only while a round is being written. The service's logs record error types, never readings, tokens or page content.
- **Notion** holds the summaries on the operator's private round pages, in the operator's own workspace.
- **The operator's computer** holds the local viewer's sign-in credentials in the operating system's credential store.
- **Oura** keeps the original records in the operator's Oura account.

Railway, Notion and any other service the operator uses process data under their own privacy policies.

## Retention and deletion

The service keeps no copy of the readings after a round is written. The encrypted Oura tokens remain until the operator revokes access or deletes the service. Round summaries stay in Notion until the operator deletes them. Any copies the operator makes elsewhere follow that service's retention and the operator's settings.

To stop and remove the data, the operator can:

1. revoke Ring Training Log under authorized applications in the Oura account, which stops all further access;
2. delete the Railway service and its storage volume, which removes the encrypted tokens and job records;
3. delete the round summaries in Notion and any copies made elsewhere;
4. delete the local viewer's saved credentials from the computer's credential store.

Revoking access leaves the original records in the operator's Oura account, which the operator manages directly with Oura.

## Security

All connections use HTTPS. Oura tokens are encrypted at rest with a key held only in the service's private settings. The service accepts Notion notifications only when their signature is valid, and it acts only on new round pages in the operator's coaching-rounds page.

## Contact and changes

The operator handles privacy requests through the contact email registered for this application. The operator will update this policy before changing what is collected, where it is stored or shared, or the number of users.
