## Qumolo
### Standard Operating Procedure for Data Backup

Version Approved by: Grant Ball<br>
Date: 12-01-2022

## Purpose

Backing up and restoring a company's data is extremely valuable because data is irreplaceable. You can always reconfigure a system's settings but data is not as easy to replicate. Properly backing up data, infrastructure configurations, and hosted data will mean that it can easily and quickly be restored and that it will not be affected by any outside threats.

## Scope
Data backup can apply to any business big or small. Losing data would equate to loss of time and valuable information that a company may never be able to recreate.

## Definitions/Acronyms
* Hot site storage -  Hot site for storage means that you need access to it constantly and it is being run 24/7 so that at a minute's notice you can retrieve any data that is needed. It can also house customer data.

* Warm site storage - Warm site storage is data that is accessed less frequently because it is a slower process to retrieve the data instead of instantaneous.

* Cold site storage - Cold site storage is essentially just hard drives that are not plugged in sitting in a secure room. This kind of storage takes a long time to retrieve and get running. Cold site storage is more for protecting against a system wide crash.

* VM - virtual machine

## Procedures

### Step 1:  Choosing the companies back up method/methods
* Step 1.1: Cold storage sites are always a good way to protect your company from complete system failure and are relatively inexpensive.
* Step 1.2: Warm storage would allow easier access if something went wrong with a single VM and it would allow much more frequent backups than cold storage.

### Step 2: Determining how often we utilize the backup methods
* Step 2.1:Depending on how far away the storage facility is a backup should be done twice a month to every month.
* Step 2.2: Warm storage is much easier to backup and should be automatically backed up every night around midnight to save the progress of the day.

### Step 3: Choosing how to implement the storage methods
* Step 3.1:The cold storage site should be somewhere close enough that it is easy enough to get to so that backups are able to be done every half month to a month. The company will have to supply the storage site.
* Step 3.2: For the warm site we will have to discuss what service to go with to have storage servers available. Servers are a big investment to setup for a individual company. Utilizing a service like AWS that specializes in servers takes a huge upfront expense and makes it a small monthly expense. It also will give the ability to expand your storage as needed.

#### Review Procedure

* Data backup and restoring is one of the most important aspects of protecting your company and making it run smoothly. With each level of convenience comes more cost.


### Change Log:
* 11-30-2022 - Grant Ball
* 12-01-2022 - Cameron Griffin