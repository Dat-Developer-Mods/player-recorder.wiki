# Event Store Formats
The events are made up of multiple discrete components that can be stored in multiple ways.

Currently, only one storage method has been implemented.

## File Store
Store the events in a single file, where each event is a new line in the file, and each component of the event is separated using a space.