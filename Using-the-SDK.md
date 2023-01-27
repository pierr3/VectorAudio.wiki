# Using the SDK

### Introduction

VectorAudio features a simple interface to allow you to read in real time which stations are transmitting on all the channels you are listening to. This can be useful in the development of a Radio Direction Finder tool, for example.

### Interface

VectorAudio run an HTTP (HTTPS is not supported) server on 0.0.0.0:49080 (see below to change the port). 

Two endpoints are implemented:

`GET /* -> returns 'VectorAudio/0.0.0' with the current version string`

`GET /transmitting -> returns nothing or a comma delimited list of callsigns which are transmitting`

Examples:
`GET /transmitting -> EJU1652,LSGG_TWR`
`GET /transmitting -> AFR007`

### Changing the default port

The default port of 49080 can be changed through the config.toml file by adding or changing the following:

>
> [general]
>
> api_port = 69420
>

### Limitations
- HTTPS is not supported
- The data is updated only every 500ms
- There are two threads running the webserver, more than two concurrent requests might be slightly delayed
   - This should not be an actual issue in practice, call the endpoint as often as you like