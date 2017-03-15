Page to contain all the information referred to Django models and migrations from existent data.

## Models

### Initiative
Existing data, stored in a csv file, exported from cartoDB. 

**Existing columns in the table**

Descriptive:
* _ini_name_. Name of the initiative
* _ini_descri_. Description of initiative.
* _ini_web_. Link to initiative-related website.
* _ini_twitter_. Twitter account, refered as url or username.
* _ini_facebook_. Url of a facebook account.
* _ini_topic_, _ini_space_, _ini_agent_. Closed lists of cathegories.	
* _ini_mail_, _ini_id_. Email columns. 

Related to location:
* _city_. Name of city.	
* _state_. Country, can be discarded and displaced to _City_ model.
* _literal_, _ini_addres_. Postal address.	
* _distrito_. Sometimes a full address, sometimes other things. -_-
* _lon_. Longitude.
* _lat_. Latitude.	
	
Idiosincratic and discardable:
* _column_1474891333639_. Empty, can be discarded.
* _the_geom_. Idisioncratic way of storing geometry in cartoDB. Not necessary, can be discarded.
* _cartodb_id_. Idisioncratic, can be discarded.
* _updated_at_. Empty in most cases. Can be discarded.
* _created_at_. Empty in most cases. Can be discarded.

### City
Data to be created. Let's start with a minimum number of fields. Let's make it grow from that.

**Fields**
* _name_. Name of city.
* _state_. Closed list of countries. Displaced from initiative.
* _latlon_. Position of city center.


