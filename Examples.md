As most data types within Zendesk do not change often (e.g. Groups, Help Center Categories, Custom Fields, etc.), in most cases developers may choose to simply fetch all records within the data types, and Insert/Update the records as appropriate.

Some data types in Zendesk are constantly receiving new records or updates, such as Organizations, Users, Tickets, and HelpCenter articles. To efficiently fetch only the records that have been created or changed recently, a developer can pass in the date of the last successful request, and the Incremental Input step will return all of the ID numbers that have been created or updated. Another step can then be used to fetch the details of those tickets, users, organizations, or HelpCenter articles.

## Loading Zendesk Objects

[[[images/Zendesk_ETL_Example_01.png | width = 600px]]](images/Zendesk_ETL_Example_01.png)


## Loading Ticket Audits

[[[images/Zendesk_ETL_Example_02.png | width = 600px]]](images/Zendesk_ETL_Example_02.png)

## Sample PDI Jobs

[Download](files/ZendeskExample.zip)