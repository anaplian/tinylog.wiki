# TinyLog Data Model

## Users
### username
String (<30 chars). The user's username used to identify them throughout the app. This must be unique and cannot be changed.
### display_name
String (<30 chars, optional). If present, this is what will be displayed when a user is rendered on the site (otherwise the user's username will be shown). This is optional and does not need to be unique.
### password
String. The user's password used to authenticate them.