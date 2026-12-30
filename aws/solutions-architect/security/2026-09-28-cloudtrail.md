## Cloudtrail
- [Overview](#overview)

### Overview

* `Cloudtrail` provides governance, compliance, and audit for your aws account and is enabled by edfault
  - you can get history of events/api calls made within your aws account by the:
    1. console
    2. sdk
    3. cli
    4. aws services
      ![alt text](images/cloudtrail/image.png)
  - you can sync logs from `cloutrail` into `cloudwatch logs` or `s3`
* `Cloudtrail` auto logs management events 
  - management events are operations that are performed on resources in your aws account
    - like configuring security, creating a subnet, etc
    - can separate read events from write events
* Data events are not logged by `cloudtrail` because of high volume operations
  - data events are resource level events like
    * `GetObject` events that happen on an s3 bucket
* `Cloudtrail insights` detect unusual activity in an account
  - inaccurate resource provisioning
  - hitting service limits
  - burst of aws iam actions
  - gaps in periodic maintenance activity
  * insights analyze normal management events to create a baseline
    - you can integrate with s3 for retention or even trigger an `eventbridge event` for automation
* `Cloudtrail` by default retains events for up to 90 days
  - if you need more than that you'll need to ship to s3 and can view them through integration with `athena`
    ![alt text](images/cloudtrail/image-1.png)
* 3 types of integrations for response to events
  - `eventbridge`: triggered by api call in `cloudtrail`
    * by far the fastest most reactive way
  - `Cloudwatch Logs`: events can be streamed to `cloudwatch`
    * can perform metric filter 
  - `S3`: events delivered every 5min
    * for analytics, retention, long term storage, etc