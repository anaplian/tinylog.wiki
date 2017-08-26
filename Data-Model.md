# TinyLog Data Model

## User
### username
String (<30 chars). The user's username used to identify them throughout the app. This must be unique and cannot be changed.
### display_name
String (<30 chars, optional). If present, this is what will be displayed when a user is rendered on the site (otherwise the user's username will be shown). This is optional and does not need to be unique.
### password
String. The user's password used to authenticate them.

## Log
### owner
User. The user that has admin rights over the log.
### name
String (<30 chars). The display name for the log.
### description
String (<300 chars, optional). A short description of the log.
### entries
List[Entry]. The log entries that belong to this log.
### created_at
DateTime. The date/time at which the log was created.

## Entry
### title
String (<30 chars). The display name for the log entry.
### description
String (<300 chars, optional). A short description of the log entry.
### labels
List[Label]. The labels that have been applied to this log entry.
### author
User. The user that created the log entry.
### created_at
DateTime. The date/time at which the entry was created.

## Label
### log
Log. The log to which the label belongs.
### title
String (<30 chars). The display name for the label.
### color
String (6 chars). The hex code for the color of the label.

## LogPermission
### log
Log. The log to which this permission applies.
### user
User. The user to which this permission applies.
### read
Boolean (default false). Whether or not the user has read access to the log.
### write
Boolean (default false). Whether or not the user can add entries to the log.
### admin
Boolean (default false). Whether or not the user has admin access to the log. 
Admins can delete the log, edit log metadata and invite other users to the log.