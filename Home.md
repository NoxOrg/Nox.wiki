Welcome to the Nox.Generator wiki!

Features Not supported at the moment:
* Foreign Key(s) to an Entity with multiple primary keys
* Keys of compound types (StreetAddress, LatLong etc)
* Post related entities Ids for Many relations, this needs to be done using Navigation Property (this means will create a new related entity) or do a second call to create a relation to an existing entity
   * Our navigation property are producing a circular relation that can not be used
* Nested Owned Relationships 
* Localization
   * Entities with compound keys
   * Expand Entities will return default culture translations
   * Owned Entities do not support localized fields

