# Introduction
EventService is a screen unique service that enables the tracking of events that are independant from two entities interacting. This service was created to track the different quest and statistic relevant player actions and game events that occur.

## Usage
The EventService is established when a new Screen is switched to or created. This service may then be accessed using the Service locator EventService getEventService() method. You may then access the EventSerivce's EventHandler using EventHandler getGlobalEventHandler() and from there add listeners and triggers as a standard EventHandler.

Please see [Event System](https://github.com/UQcsse3200/2024-studio-2/wiki/Event-System) for more information