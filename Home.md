## Action

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Agent Location

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Agent Movement

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Algorithm

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Architecture

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Arithmetic

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Asc

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Attribute

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Autosave

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Background

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Batch

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Bdi

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Behavior

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Camera

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Cast

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Chart

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Clustering

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Color

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Comodel

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Comparison

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Communication

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Condition

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Constant

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Container

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Csv

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Cycle

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Date

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Database

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Dem

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Dgs

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Diffusion

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Dimension

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Display

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Distribution

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Dxf

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Edge

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Elevation

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Enumeration

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Equation

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Experiment

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Facet

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## File

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Filter

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Fipa

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Fsm

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Geometry

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Gis

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Global

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Graph

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Graph Weight

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Gml

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Grid

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Graphic

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Graphic Unit

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Gui

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Halt

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Headless

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Hydrology

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Image

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Import

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Inheritance

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Init

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Inspector

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Layer

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Length Unit

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Light

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## List

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Load File

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Logical

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Loop

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Matrix

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Math

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Map

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Mirror

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Model

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Monitor

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Multi Level

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Multi Criteria

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Multi Simulation

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Neighbors

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Network

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Nil

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Node

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Obj

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Obstacle

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Opengl

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Operator

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Optimization

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Osm

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Output

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Overlay

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Parameter

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Pause

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Permanent

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Physics Engine

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Point

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Probability

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Pseudo Variable

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## R

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Random

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Random Operator

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Raster

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Regression

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Reflex

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Refresh

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Save File

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Scheduler

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Serialize

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Shape

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Shapefile

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Shortest Path

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Skill

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Sound

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Spatial Computation

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Spatial Relation

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Spatial Transformation

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Species

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Sport

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Statistic

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## String

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Surface Unit

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Svg

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## System

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Task Based

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Ternary

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Text

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Texture

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Test

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## 3D

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Tif

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Time

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Time Unit

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Topology

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Torus

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Transport

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Txt

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Type

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Update

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Volume Unit

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Weight Unit

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Write

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## Xml

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
## World

### player_perception_cone


**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### init_species_to_send

- *species_list* (list)

**Result**: Initialize the species to send to unity

**Returns**: None

---
### send_message

- *players* (list)
- *mes* (map)

**Result**: send a message to the Unity Client

**Returns**: None

---
### send_world


**Result**: send the current state of the world to the Unity Client

**Returns**: None

---
### send_geometries

- *geoms* (list)
- *heights* (list)
- *players* (list)
- *geometry_colliders* (list)
- *is_3D* (list)
- *is_interactables* (list)
- *names* (list)
- *colors* (list)
- *tags* (list)

**Result**: send the background geometries to the Unity client

**Returns**: None

---
### send_init_data

- *id* (string)

**Result**: Wait for the connection of a unity client and send the paramters to the client

**Returns**: None

---
### after_sending_world

- *map_to_send* (map)

**Result**: Action trigger just after sending the world to Unity 

**Returns**: None

---
### after_sending_geometries


**Result**: Action trigger just after sending the background geometries to Unity 

**Returns**: None

---
### create_init_player

- *id* (string)

**Result**: Create and init a new unity player agent

**Returns**: None

---
### create_player

- *id* (string)

**Result**: Create a new unity player agent

**Returns**: None

---
### filter_distance

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a max distance to the player

**Returns**: None

---
### message_agents

- *ags* (list)

**Result**: Action called by the send_world action that returns the message to send to Unity (as a list of map)

**Returns**: None

---
### filter_overlapping

- *ags* (list)
- *player* (agent)

**Result**: Action called by the send_world action that returns the sub-list of agents to send to Unity from a given list of agents according to a min proximity to the other agents to send

**Returns**: None

---
### new_player_location

- *loc* (point)
- *player* (agent)

**Result**: Action called by the move_player action that returns the location to send to Unity from a given player location

**Returns**: None

---
### move_player

- *player* (agent)
- *loc* (point)

**Result**: move the player agent

**Returns**: None

---
### move_player_external

- *id* (string)
- *x* (int)
- *y* (int)
- *angle* (int)

**Result**: move the player agent 

**Returns**: None

---
### send_player_position

- *player* (agent)

**Result**: send the new position of the player to Unity (used to teleport the player from GAMA) 

**Returns**: None

---
### add_to_send_parameter

- *map_to_send* (map)

**Result**: add values to the parameters sent to the Unity Client

**Returns**: None

---
### send_parameters

- *player* (agent)

**Result**: Send the parameter to Unity to intialized the connection

**Returns**: None

---
### add_background_data

- *geoms* (list)
- *names* (list)
- *tag* (string)
- *is_3D* (boolean)
- *is_interactable* (boolean)
- *height* (float)
- *color* (rgb)
- *collider* (boolean)

**Result**: Add background geometries from a list of geometries,a optional list of name (one per geometry), their heights, their collider usage, and an optional tag

**Returns**: None

---
### loc_to_send


**Result**: None

**Returns**: the location to send to Unity

---
### add_to_map

- *map* (map)
- *ag* (agent)

**Result**: None

**Returns**: other elements than the location to add to the data sent to Unity

---
### to_map

- *precision* (int)
- *ag* (agent)

**Result**: None

**Returns**: a map containing all the information to sent to unity concerning an agent

---
