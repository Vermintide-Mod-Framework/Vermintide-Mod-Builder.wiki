Publish an existing mod to Steam Workshop.

    vmb publish <mod_name> [-d <description>] [-t <title>] [-l <language>] 
                           [-v {private|public|friends}] [-c <content_folder>]
                           [--tags "<tag1>; <tag2>;..."]
                           [--ignore-errors] [--verbose] [--clean] [--source]

### Description

This will create a .cfg file (named `itemV1` or `itemV2` by default depending on the game, can be overwritten with `--cfg` param) for a mod if it doesn't exist then build and publish the mod to workshop as a new item.
If .cfg file is present it shouldn't have `published_id` in it.  

### Parameters

### Use cases

Publishing for another game:

    vmb publish <mod_name> -g={1|2}

Create a private beta branch of a mod:

    vmb publish <mod_name> --cfg=itemBeta --content=bundleBeta --visibility={private|friends}


