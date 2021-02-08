# Agenda
To make easy to follow, here is a list of APIs:
1. [Create a subscription](https://github.com/getmiso/miso-subscriptions/wiki/Subscription-HOW-TO#create-a-subscription)
2. [Update a subscription](https://github.com/getmiso/miso-subscriptions/wiki/Subscription-HOW-TO#update-a-subscription)
3. [Except a subscription](https://github.com/getmiso/miso-subscriptions/wiki/Subscription-HOW-TO#except-a-subscription)
4. [List a subscription](https://github.com/getmiso/miso-subscriptions/wiki/Subscription-HOW-TO#list-a-subscription) (deprecated, using select instead)
5. [Select a subscription](https://github.com/getmiso/miso-subscriptions/wiki/Subscription-HOW-TO#select-a-subscription)

# Create a subscription
## Description 
To create a subscription, client invokes the this lambda function `subscriptions-{stage}-create`. The description on how to use it also can be found [here](https://github.com/getmiso/miso-subscriptions/wiki/Subscription-API-__-Create) and [here](https://apidoc.getmiso.com/viewer/?url=/subscription.yaml#/default/post_create). <br>
You will need `customer_id`, `residence_id` and a [schedule](https://github.com/getmiso/miso-subscriptions/wiki/Subscription-TYPE-__-Schedule)  as required parameters to create a subscription, you can specify a `service_type`, by default, all new subscription will be created with `homeclean` service.
### request parametes as json
| Parameter | Description | Type | Nullable | Default |
| -- | -- | -- | -- | -- |
| customer_id | A customer id from miso-web database | int | False | None |
| residence_id | A residence id of the customer | int | False | None |
| service_type | `homeclean`, `appclean`, `deepclean`, `petsitting`, `moving`, `marketplace`|  string | True | `homeclean` |
| schedule | A schedule | [Schedule](https://github.com/getmiso/miso-subscriptions/wiki/Subscription-TYPE-__-Schedule#schedule) | False | None |
## Request Examples
There are 3 main schedule types that subscription service currently supports. They are `DailySchedule`, `WeeklySchedule`, `MonthlySchedule`. Each type has its own schema format, but we standardize them all as a [schedule](https://github.com/getmiso/miso-subscriptions/wiki/Subscription-TYPE-__-Schedule) object. The following examples will show how to construct a json package for each type of subscription. <br>
### `DailySchedule`
**Usecase:** We use `DailySchedule` when customer wants recurring bookings every `x` days, it doesn't matter which day of the week. So a json of 3-day-daily-subscription looks like this.
```
"schedule" : {
   "schedule_type": "DailySchedule",
   "schedule_start": "2020-09-20",
   "schedule_end": null,
   "duration": [4],
   "event_start": [34200], // this is the hour where service starts in second. For example, 9:30 -> 9*3600+30*60
   "interval": 3,
}
```
Together with `customer_id` and `residence_id`, the entire json packgage that needs to be sent to subscription service looks like this
```
{
   "customer_id": 123,
   "residence_id": 234,
   "schedule": "schedule"
}
```
### `WeeklySchedule`
**Usecase:** To a degree Miso-web currently supports only this schedule type. We use this type when customer wants service to occur on certain days of a week. For example, monday and tuesday every week or every 2 weeks. So a json of this type looks like this.
```
{
   "customer_id": 123,
   "residence_id": 234,
   "schedule" : {
       "schedule_type": "WeeklySchedule",
       "schedule_start": "2020-09-20",
       "schedule_end": null,
       "day_of_week": [0, 1, 4],             // 0: Sunday, 1:Monday, 2:Tuesday, 3:Wednesday, 4:Thursday, 5:Friday, 6:Saturday.
       "duration": [4, 3, 8],
       "event_start": [34200, 34200, 34200], // this is the hour, when service starts, in second. For example, 9:30 -> 9*3600+30*60
       "interval": 2                         // this is bi-weekly schedule and change the interval to 1 if customer want weekly.
   }
}
```
This schedule will generate bookings on Sunday, Monday and Thursday every 2 weeks. 
### `MonthlySchedule`
**Usecase:** We use this when customer want to have a month schedule subscription. For example, customer wants month car wash service that occurs on the first date of the month. There are two types of monthly schedule
1. The date basis. For example,
   1. The first date of the month
   2. The last date of the month
2. The week basis. For example,
   1. The Monday of the first week of the month
   2. The Thursday of the last week of the month

The following packages are the corresponding json to the above examples.<br>

1.i and 1.ii The first day of the month, the last day of a month
```
{
   "customer_id": 123,
   "residence_id": 234,
   "schedule" : {
       "schedule_type": "WeeklySchedule",
       "schedule_start": "2020-09-20",
       "schedule_end": null,
       "day_of_month": [1, -1],             
       "duration": [4, 3],
       "event_start": [34200, 34200],        // this is the hour, when service starts, in second. For example, 9:30 -> 9*3600+30*60
       "interval": 1                         // Again, client can change this to 2 for bi-monthly event.
   }
}
```

2.i and 2.ii The Monday of the first week of the month, the Thursday of the last week of the month. The following table shows how tho set value for `week_of_month` parameter
|        | Sun | Mon | Tue | Wed | Thu | Fri | Sat |
|:------:|:---:|:---:|:---:|:---:|-----|-----|-----|
| First  | 1   | 2   | 3   | 4   | 5   | 6   | 7   |
| Second | 8   | 9   | 10  | 11  | 12  | 13  | 14  |
| Third  | 15  | 16  | 17  | 18  | 19  | 20  | 21  |
| Forth  | 22  | 23  | 24  | 25  | 26  | 27  | 28  |
```
{
   "customer_id": 123,
   "residence_id": 234,
   "schedule" : {
       "schedule_type": "WeeklySchedule",
       "schedule_start": "2020-09-20",
       "schedule_end": null,
       "week_of_month": [1, -26],            // Monday of the first week and Thursday of the last week.
       "duration": [4, 3],
       "event_start": [34200, 34200],        // this is the hour, when service starts, in second. For example, 9:30 -> 9*3600+30*60
       "interval": 1                         // Again, client can change this to 2 for bi-monthly event.
   }
}
```

A mix of 1.i and 2.ii. The first day of the week and Thursday of the last week.
```
{
   "customer_id": 123,
   "residence_id": 234,
   "schedule" : {
       "schedule_type": "WeeklySchedule",
       "schedule_start": "2020-09-20",
       "schedule_end": null,
       "day_of_month": [1],                  // First date of the month
       "week_of_month": [-26],               // Thursday of the last week
       "duration": [4, 3],
       "event_start": [34200, 34200],        // this is the hour, when service starts, in second. For example, 9:30 -> 9*3600+30*60
       "interval": 1                         // Again, client can change this to 2 for bi-monthly event.
   }
}
```

## Response Example
A successful request will receive a subscription json object as following
```
{
   "subscription":{
      "id":406858,
      "schedule_id":397179,
      "service_type":"homeclean",
      "customer":{
         "id":827159,
         "name":"김태은",
         "phone":"010-7151-2046",
         "memo":"",
         "squares":null,
         "created_at":"2019-08-30T01:45:57.798037Z",
         "updated_at":"2020-08-18T14:04:10.609719Z",
         "base_id":null,
         "address_id":null,
         "recurring":false,
         "blacklisted":false,
         "won_count":8,
         "active_count":0,
         "won_date":"2020-03-27T05:00:00Z",
         "residence_count":2,
         "default_residence_id":808273,
         "tags":[],
         "wrc":1.25,
         "subscription_count":2
      },
      "residence":{
         "id":808273,
         "province_id":88779,
         "district_id":89439,
         "town_id":89467,
         "region_id":121424,
         "recurring":false,
         "address":"393 두산위브파빌리온 B동 1722호",
         "compact_address":"393두산위브파빌리온B동1722호",
         "memo":"",
         "request":"",
         "tags":[],
         "user_id":null,
         "created_at":"2020-06-24T07:56:26.147804Z",
         "updated_at":"2020-06-24T07:56:26.147804Z",
         "house_type":"",
         "squares":null
      },
      "supplier":null,
      "alive":true,
      "value":1,
      "periodic":0,
      "schedule":{
         "thu":{
            "begin":900,
            "end":1300,
            "duration":4
         },
         "wed":{
            "begin":900,
            "end":1300,
            "duration":4
         }
      },
      "description":"주 2회: 수(오전), 목(오전)",
      "first_date":"2020-09-24T00:00:00Z",
      "end_date":null,
      "created_at":"2020-09-24T04:33:47.615862Z",
      "updated_at":null,
      "lost_reason":null,
      "exceptions":null
   }
}
```
Since we currently support only `WeeklySchedule` on backoffice, so the schedule in the subscription object has the legacy format as you can see in the object. But it can be change for the customer app.

# Update a subscription
## Description
To update an existing subscription, client invokes the this lambda function `subscriptions-{version}-update`. This api serves for 2 functionalities.
1. Terminate a subscription
2. Modify a subscription (change a schedule)
The description on how to use it also can be found [here](https://apidoc.getmiso.com/viewer/?url=/subscription.yaml#/default/post_update). <br> 
You will need `subscription_id` and `schedule_id` as required parameters for this request.
### request parameters as json
| Parameter | Description | Type | Nullable | Default |
| -- | -- | -- | -- | -- |
| subscription_id | A subscription id, obtained from subscription `get` or `create` api  | int | False | None |
| schedule_id | A schedule id, obtained from subscription `get` or `create` api | int | False | None |
| loss_reason | A loss reason id, obtained from miso-web api | int | True | None |
| schedule | A schedule | [Schedule](https://github.com/getmiso/miso-subscriptions/wiki/Subscription-TYPE-__-Schedule#schedule) | False | None |
## Request Examples
### 1. `Terminate` a subscription 
To terminate a subscription simply invoke a request to this lambda function with the following json 
```
   "subscription_id": 123,
   "schedule_id": 234,
   "loss_reason": 33,
   "schedule": null
```
### 1. `Modify` a subscription 
To modify a subscription's schedule, invoke this function with the current `subscription_id`, `schedule_id` and a new `schedule`. So the invoking data looks like this.
```
   "subscription_id": 123,
   "schedule_id": 234,
   "loss_reason": null,
   "schedule" : {
       "schedule_type": "WeeklySchedule",
       "schedule_start": "2020-09-20",
       "schedule_end": null,
       "day_of_month": [1, -1],             
       "duration": [4, 3],
       "event_start": [34200, 34200],        // this is the hour, when service starts, in second. For example, 9:30 -> 9*3600+30*60
       "interval": 1                         // Again, client can change this to 2 for bi-monthly event.
   }
```
## Response Example
A successful request will receive a subscription json object which is similar to the `create` api's response, except the `alive` field in the json object is false if client `terminate` it, indicating the subscription is successfully terminated.
```
{
   "subscription":{
      "id":406858,
      "schedule_id":397179,
      "service_type":"homeclean",
      "customer":{
         "id":827159,
         "name":"김태은",
         "phone":"010-7151-2046",
         "memo":"",
         "squares":null,
         "created_at":"2019-08-30T01:45:57.798037Z",
         "updated_at":"2020-08-18T14:04:10.609719Z",
         "base_id":null,
         "address_id":null,
         "recurring":false,
         "blacklisted":false,
         "won_count":8,
         "active_count":0,
         "won_date":"2020-03-27T05:00:00Z",
         "residence_count":2,
         "default_residence_id":808273,
         "tags":[],
         "wrc":1.25,
         "subscription_count":2
      },
      "residence":{
         "id":808273,
         "province_id":88779,
         "district_id":89439,
         "town_id":89467,
         "region_id":121424,
         "recurring":false,
         "address":"393 두산위브파빌리온 B동 1722호",
         "compact_address":"393두산위브파빌리온B동1722호",
         "memo":"",
         "request":"",
         "tags":[],
         "user_id":null,
         "created_at":"2020-06-24T07:56:26.147804Z",
         "updated_at":"2020-06-24T07:56:26.147804Z",
         "house_type":"",
         "squares":null
      },
      "supplier":null,
      "alive":false,
      "value":1,
      "periodic":0,
      "schedule":{
         "thu":{
            "begin":900,
            "end":1300,
            "duration":4
         },
         "wed":{
            "begin":900,
            "end":1300,
            "duration":4
         }
      },
      "description":"주 2회: 수(오전), 목(오전)",
      "first_date":"2020-09-24T00:00:00Z",
      "end_date":null,
      "created_at":"2020-09-24T04:33:47.615862Z",
      "updated_at":null,
      "lost_reason":null,
      "exceptions":null
   }
}
```

# Except a subscription
## Description
To update an existing subscription's schedule on the event/booking level (exceptions), client invokes the this lambda function `subscriptions-{version}-except`. This function will create an issue on the `issues` table and wait for the approval. Client will need `subscription_id`, `exception_type`, `schedule_id`, `overridden_event`, `scheduled_event` as required parameters for this request. This api serves for 2 functionalitites
1. Delete an upcoming event
2. Modify/Reschedule an upcoming event 

The same api calls will be applied if client want for delete/modify an exceptional event.
### request parameters as json
| Parameter | Description | Type | Nullable | Default |
| -- | -- | -- | -- | -- |
| subscription_id | A subscription id, obtained from subscription `get` or `create` api  | int | False | None |
| schedule_id | A schedule id, obtained from subscription `get` or `create` api | int | False | None |
| exception_type | `del`, `mod` we only support these two | string | False | None |
| overridden_event | An [event](https://github.com/getmiso/miso-subscriptions/wiki/Subscription-TYPE-__-Event) | int | True | None |
| replace_supplier | `true` when customer want to replace supplier for this particular event | bool | True | False |
| supplier_id | A current supplier id | int | True | None |
| scheduled_event | An [event](https://github.com/getmiso/miso-subscriptions/wiki/Subscription-TYPE-__-Event), obtained from subscription `list` api | int | True | None |
| auto_fulfill | If this is true, no issue will be created and the exception is auto fulfilled | bool | True | False |
## Request Examples
### 1. `Delete` an upcoming event 
To delete an event, invoke a request with the following package
```
{
   "exception_type": "del",
   "replace_supplier": false,
   "subscription_id": 406795,
   "schedule_id":397144,
   "scheduled_event": {
      "schedule_id":397144,
      "subscription_id":406795,
      "schedule_type":"WeeklySchedule",
      "date":"2020-10-08T00:00:00.000Z",
      "supplier_id":null,
      "begin":9,
      "end":13,
      "duration":4,
      "exception":false
   }
}
```
### 2. `Modify` an upcoming event 
To modify an event, invoke a request with the following package
```
{
   "exception_type":"mod",
   "replace_supplier":false,
   "subscription_id":406795,
   "schedule_id":397144,
   "overridden_event":{
      "schedule_id":397144,
      "subscription_id":406795,
      "schedule_type":"WeeklySchedule",
      "date":"2020-10-19T00:00:00.000Z",
      "supplier_id":null,
      "begin":9,
      "end":13,
      "duration":4,
      "exception":false
   },
   "scheduled_event":{
      "schedule_id":397144,
      "subscription_id":406795,
      "schedule_type":"WeeklySchedule",
      "date":"2020-10-08T00:00:00.000Z",
      "supplier_id":null,
      "begin":9,
      "end":13,
      "duration":4,
      "exception":false
   }
}
```
### 1. `Add` an upcoming event 
To add an event, invoke a request with the following package
```
{
   "exception_type": "add",
   "replace_supplier": false,
   "subscription_id": 406795,
   "schedule_id":397144,
   "overridden_event": {
      "schedule_id":397144,
      "subscription_id":406795,
      "schedule_type":"WeeklySchedule",
      "date":"2020-10-08T00:00:00.000Z",
      "supplier_id":null,
      "begin":9,
      "end":13,
      "duration":4,
      "exception":false
   }
}

```
By default, exception type of `add` will be auto-fulfilled.
## Response Example
A successful request will receive status code of `200` with a following response
```
{
    "exception": {
        "schedule_exception_id": 123,
        "issue_id": 123,
        "issue_revision_id": 123
    }
}
```
User then can visit the issue page to approve the request.

# List a subscription
To list all upcoming events for a subscription, client invokes the this lambda function `subscriptions-{version}-list`. Client will need `subscription_id` and `schedule_id` as required parameters. You can also find docs on how to use this api [here](https://apidoc.getmiso.com/viewer/?url=/subscription.yaml#/default/get_list). **If an exceptional event has not been fulfilled yet, it won't be shown in this api call**.
### request parameters as json
| Parameter | Description | Type | Nullable | Default |
| -- | -- | -- | -- | -- |
| subscription_id | A subscription id, obtained from subscription `get` or `create` api  | int | False | None |
| schedule_id | A schedule id, obtained from subscription `get` or `create` api | int | False | None |
| start_afer | all events due after this date | string | True | now |
| end_before | all events due before this date | string | True | None |
| number_of_events | number of event client want to get | int | True | 20 |
## Request Example
Invoking the function with the following json 
```
{
   "subscription_id": 123,
   "schedule_id": 234,
   "start_after": "2020-08-19T00:00:00Z",
   "end_before": "2020-08-19T00:00:00Z",
   "number_of_events": 100
}
```
## Response Example
A successful request will receive a list of events with the event has [this](https://github.com/getmiso/miso-subscriptions/wiki/Subscription-TYPE-__-Event) schema. 
```
{
   "events":[
      {
         "schedule_id":376349,
         "subscription_id":386000,
         "schedule_type":"WeeklySchedule",
         "date":"2020-10-02T00:00:00Z",
         "supplier_id":null,
         "begin":9,
         "end":13,
         "duration":4,
         "exception":false
      }
   ]
}
```
# Select a subscription
To query data for a subscription or a list of supplier and all associated events of those subscriptions, client invokes the this lambda function `subscriptions-{version}-select`. Client will need an array of `subscription_ids` and/or `residence_ids` as required parameters. **If an exceptional event has not been fulfilled yet, it won't be shown in this api call**.
### request parameters as json
| Parameter | Description | Type | Nullable | Default |
| -- | -- | -- | -- | -- |
| ids | an array of subscription's ids | [int] | True | None |
| residence_ids | an array of residences | [int] | True | None |
| start_after | all events due after this date | date | True | now |
| end_before | all events due before this date | date | True | None |
| number_of_events | number of event client want to get | int | True | 20 |
## Request Example
Invoking the function with the following json 
```
{
   "ids": [123],
   "start_after": "2020-08-19T00:00:00Z",
   "end_before": "2020-08-19T00:00:00Z",
   "number_of_events": 100
}
```
## Response Example
A successful request will receive subscription object with the following format.
```
```