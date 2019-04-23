Main idea behind neverforget is to persist data forever. Without tampering, data should exist but with possibilities of revision. This document will outline the initial idea for it.


### IPFS Layer

Data will be stored through the IPFS layer, which would persist it. 

#### Core concepts

A file is anything that goes down the IPFS layer

1. File can not be deleted
2. File can be edited using IPFS inbuilt versioning system
3. File will have edit history, can revert if required
4. File is searchable / is in a common index

#### Tag file

A tag file is a **json** that would contain data that are not part of a incident or document. A tag file can describe

1. Politician
2. Place
3. Institute / Organization

Tag file schema

```javascript
{
    id: "unique id",
    entity: "full name of the entity related to the tag",
    source: "any url for the entity"
}
```

All tag files are also immutable, but can have edits. The edits will be recorded overtime.

#### Meta file

Each document uploaded the system will first create a meta file which is essentially a **json** file with the data related to the incident.

```javascript
{
    id: "unique id for document, also the file name",
    desc: "a text description, media can accompany",
    tags: [<essentially list of people / places / things involved in this, each tag is a hash],
    hasMedia: <true / false>,
    mediaType: <"audio" / "video" / "document" / "image">,
    source: "a url link of any related source"
}
```

Meta files are immutable. Edit to meta file would be a new file with a hash link to the previous version.
We use IPFS internal versioning for the task.

