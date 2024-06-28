## Using the Updater:
To use the updater, run ``python tgmtool.py update source <path_to_old_tgm> dest <path_to_store_updated_tgm> type_ref <new_blank_tgm> name_mapping <json_file_of_updated_names>``

Both the type_ref and name_mapping for updating pre-KG0.9.6 to KG0.9.6 are supplied. If you need to customize the update process, save a blank TGM with the desired mod(s) loaded, then create a name mapping following the instructions below.

## Creating a Mapping:
Due to current code limitations, the entries in a mapping must be ordered such that any name which maps to a name that is also being remapped must come _after_ the name it is being remapped to.

Correct Example:
```
{
   "KARG": "KARG_CAPTAIN",
   "JHAENGUS": "KARG",
}
```
This will move "KARG" into "KARG_CAPTAIN", then "JHAENGUS" into "KARG", preserving both objects

Incorrect Example:
```
{
   "JHAENGUS": "KARG",   
   "KARG": "KARG_CAPTAIN",
}
```
This will move "JHAENGUS" into "KARG", causing a collision that will result in one of the objects being replaced with a captain if both are present in the TGM being updated. Then, "KARG" is moved into "KARG_CAPTAIN", guaranteeing that the hero Jhaengus will always be overwritten.



