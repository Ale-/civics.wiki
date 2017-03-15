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
* _ini_topic_, _ini_space_, _ini_agent_. Closed lists of categories.	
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

## Categories

### Current

#### Topic
Lista de posibles valores que puede tener la Temática de una Actividad o la temática general de las actividades que organiza una Iniciativa (atributo *ini_topic* de la tabla *iniciativas* y atributo *act_topic* de la tabla *actividades*).

Esta lista de valores ha sido confeccionada mediante diversos talleres y dinámicas realizados con las propias iniciativas

* **Apoyo Mutuo y Cuidados**
Crianza, Salud, Soberanía Alimentaria, Banco de Alimentos, Gastronomía, Nutrición, Comida y Excedentes, Bienestar Animal...
* **Arte Urbano**
Graffitti, Intervenciones artísticas....
* **Cultura libre**
Ciencia, Tecnología, Software Libre, Cultura Hacker, Identidad Digital, Datos, Sociedad, Gestión cultural, Edición, Musica, Cine, Artes Visuales...
* **Deporte**
* **Derechos e Igualdad**
Género, Feminismo, Derechos Humanos, Decolonialismo, Comunidades Indígenas...
* **Ecología Urbana y Consumo**
Permacultura, Agricultura Urbana, Producción Ecológica, Banco de Semillas, Ruralización, Huertos Urbanos, Ecología, Sostenibilidad, Contaminación, Ecoturismo, Reciclaje
* **Economía Colaborativa**
Economía Social, Autogestión, Decrecimiento, Banca Ética, Banco de Tiempo, Moneda Social, Microfinanciación, Propiedad Compartida, Trueque, Cadena de Servicios, Trabajo Compartido, Consumo Colaborativo, Producción Colaborativa, DIY...
* **Educación Expandida**
Educación, Emprendizaje, Intercambio de Conocimientos, Conocimiento Compartido, Inteligencia P2P
* **Mediación y Facilitación**
Intermediación, Facilitación, Desarrollo social y comunitario, Visibilización, Cartografías y Mapeos, Redes...
* **Movilidad Sostenible**
Calles tranquilas, Carsharing, Carpooling, Bicicletas
* **Política y Gobernanza**
Gobernanza, Políticas Públicas, Energía, Datos Abiertos, Justicia, Transparencia, Participación, Periodismo P2P, Comunes, Presupuestos Participativos...
* **Urbanismo y Patrimonio**
Urbanismo, Arquitectura, Geografía, Vivienda Compartida, Solares Vacíos, Muros, Mobiliario y Dispositivos, Diseño, Autoconstrucción, Derivas...
* **Otra**

#### Space
Lista de posibles valores que puede tener el tipo de espacio donde se desarrolla u organiza la iniciativa (atributo *ini_space* de la tabla *iniciativas*):

* **Centro Social**
* **Derivas y Rutas Urbanas**
* **Despensas Solidarias y Bancos de Intercambio**
* **Digital**
* **Espacio de Encuentro Diálogo y Corresponsabilidad**
* **Escuela Popular**
* **Huerto Urbano**
* **Infraestructuras y/o Intervenciones Urbanas**
* **Medios de Comunicación Vecinales**
* **Mercado Social**
* **Solares y Espacios Recuperados**
* **Espacio de Trabajo Colaborativo**
* **Otros**

#### Agent
Lista de posibles valores que puede tener el tipo de agente impulsor de la iniciativa (atributo *ini_agent* de la tabla *iniciativas*)

* **Administración Pública**
* **Asambleas Populares, Mareas, Plataformas y Grupos de Trabajo**
* **Conquistas Ciudadanas del Pasado**
* **Empresa Social/Startup**
* **Iniciativa Ciudadana**
* **Organizaciones y Asociaciones de Vecinos**