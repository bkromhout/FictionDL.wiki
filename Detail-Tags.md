# Detail Tags
FictionDL allows you to manually provide most of the story details it supports in the input file, which are then used when generating the final ePub file for that story.

This is how you would use detail tags in the input file:
```
# Provide the story URL as usual...
https://www.fanfiction.net/s/11596053/1/Harry-Potter-Treasure-Hunter

# Then, provide any number of detail tags on subsequent lines.
@fdl:title=Custom Title
@fdl:summary=A really cool story!

# Not all sites support all of the details which FictionDL does,
# so you can use this feature to work around that.
# For example, FanFiction.net doesn't support warnings.
@fdl:warnings=Too awesome for life
```
The resulting ePub will have the custom title, summary, and warnings applied to it.

Some things to keep in mind:
* Detail tags are applied to the first story link above them
* If a detail tag is repeated, the value given for the last one wins
* Only some details can be specified with detail tags, the list of supported detail tags is below

### Supported Detail Tags
The following detail tags are currently supported:
* `@fdl:title`
* `@fdl:author`
* `@fdl:summary`
* `@fdl:series`
* `@fdl:ficType`
* `@fdl:warnings`
* `@fdl:rating`
* `@fdl:genres`
* `@fdl:characters`
