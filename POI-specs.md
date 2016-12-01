## NavCog POIs spec (as of Nov 29th, 2016)

|Attribute Name|Value|
|---|---|
|`major_category`|`_nav_poi_` (required)|
|`sub_category`|`(CATEGORY)` (required)|
|`minor_category`|`(FLAG)*`|
|`heading`|orientation of the information (North=0,East=90,West=-90,South=180,-180), not specified = 0|
|`angle`|effective angle from the heading to both side (angle=45 makes 90 degree), not specified = 180|
|`height	`|floor of the poi (required)|
|`name`|name of the POI|
|`long_description`|long description of the POI|

### CATEGORY: NavCog special POIs category

|Category|option|timing|condition|
|---|---|---|---|
|`_nav_info_`||**Before start**|distance&lt;3 from link source, heading=linkHeading|
|`_nav_info_`||**Before end**|distance&lt;3 from link target, heading=linkHeading|
|`_nav_info_`||**Approaching**|distance&lt;5, heading=linkHeading|
|`_nav_info_`||**Approaching**|distance&lt;5, heading=Link2POI|
|`_nav_floor_`||**About Floor**|distance&lt;3, heading=linkHeading|
|`_nav_corner_landmark_`||**About Corner (at the)**|distance&lt;3, heading=Target2POI|
|`_nav_corner_end_`||**About Corner**|distance&lt;3, heading=Target2POI|
|`_nav_elevator_`|**elevator flags**|**Before End**|distance&lt;3, heading=linkHeading|
|`_nav_elevator_equipments_`|**elevator flags**|**On Elevator**|distance&lt;3, heading=none|
|`_nav_obstacle_`||**Approaching**|when exceeds limit of objects along a link|
|||||
|~~`_nav_corner_`~~|**deprecated, use `_nav_info_`**|**Before End**|distance&lt;3, heading=Link2POI|
|~~`_nav_object_`~~|**deprecated, use `_nav_corner_`**|**About Corner (at the)**|distance&lt;3, heading=Target2POI|
|~~`_nav_scene_`~~|**deprecated, use `_nav_info_`**|**Approaching**|distance&lt;5, heading=Link2POI|
|~~`_nav_shop_`~~|**deprecated, use `_nav_info_`**|**Approaching**|distance&lt;5, heading=Link2POI|
|~~`_nav_live_`~~|**deprecated, use `_nav_info_`**|**Approaching**|distance&lt;5, heading=Link2POI|
|~~`_nav_sign_`~~|**deprecated, do not use**|||

### FLAGS:

|flag|description|
|---|---|
|`_flag_caution_`|append **"Caution, "** to the poi description and make the reading timing to **Before start** for `_nav_info_` and `_nav_floor_`|
|`_flag_singular_`|if exists, read description as singular "**a** poi **is** on your (left/right)"|
|`_flag_plural_`|if exists, read description as plural "poi **are** on your (left/right)"|
|`_flag_onomastic_`|if exists, read description as onomastic "poi **is** on your (left/right)"|
|`_button_(left,right,middle)[_braille]_`|flag for `_nav_elevator_`|
|`_button[_wc]_(left,right)[_braille]_`, `_voice_guide_`|flag for `_nav_elevator_equipments_`|


### POI reading timing

Each navigation instruction is associated with a link.
* 

|Timing|example|
|---|---|
|Before navigation start|Before start timing for the first link read **"(_name_, _long_description_)"**|
|Navigation start|**"68 meters to somewhere destination name"**|
|Before start|Before link navigation, read **"(_name_, _long_description_)**|
|Link navigation|**"proceed 7 meters... and make a slight left turn"**|
|Link approached|**"make a light left turn"**|
|Before end|Before link approached, read **"(_name_, _long_description_)"**|
|After navigation end|read NavCog destination POI **"(_long_description_)"**| 
|About Floor|"proceed 7 meters... **(_name_, _long_description_)** and make a slight left turn"|
|About Corner (at the)|"proceed 7 meters... and make a slight left turn **_at the_ (_name_, _long_description_)**"|
|About Corner|"proceed 7 meters... and make a slight left turn **description**"|
|Approaching|read **"(_name_, _long_description_) on your (left/right)"** when user is approaching to the poi|
|On Elevator|read about elevator equipment based on flags when the user might get on the elevator (when user faces the direction after elevator) |

----

### NavCog destination POI spec

|Attribute Name|Value|
|---|---|
|`name`|name of the shop/restaurant|
|`long_description`|description of the shop/restaurant|

the long_description will be read after the user arrived the destination.