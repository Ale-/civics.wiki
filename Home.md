Civics
========

Models
------

### City
Data to be created. Let's start with only the two basic fields, name and ubication in the map. Let's make it grow from that.

**Fields**
* Name. 
* Latlon.

### Initiative
Existing data, stored in a csv file, exported from cartoDB. 

**Existing columns in the table**

Descriptive:
* _ini_name_. Name of the initiative
* _ini_descri_. Description of initiative.
* _ini_web_. Link to initiative-related website.
* _ini_twitter_. Twitter account, refered as url or username
* _ini_facebook_. Url of a facebook account.
* _ini_topic_, _ini_space_, _ini_agent_. Closed lists of cathegories.	
* _ini_mail_, _ini_id_. Email columns. 

Related to location:
* _state_. Country, can be discarded and displaced to _City_ model.
* _literal_. Postal address.	
* _the_geom_.	
* lon	
* lat	
* ini_addres	
* distrito	
* city	

Idiosincratic and discardable:
* _column_1474891333639_. Empty, can be discarded.
* _cartodb_id_. Idisioncratic, can be discarded
* _updated_at_. Ask.	
* _created_at_. Ask.



