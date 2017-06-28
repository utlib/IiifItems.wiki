IIIF Toolkit supports user access permissions for the default Omeka levels. Certain paths/functions are blocked off according to authorizations afforded to each level.

| Task/Page | Super User | Administrator | Contributor | Researcher | Public |
| --- | --- | --- | --- | --- | --- |
| *Annotator* |
| Mirador annotator | Allow | Allow | Allow | Deny | Deny |
| Annotation endpoint | Allow all | Allow all | <ul><li>Allow indexing on all</li><li>Allow creating on own items</li><li>Allow updating and deleting own annotations</li><li>Deny setting public/featured flags on all</li></ul> | Deny | Deny
| *Manifests* |
| With ```/admin/``` prefix | Show all items, no ```annolist.json``` | Show all items, no ```annolist.json``` | Show all items, no ```annolist.json``` | Show all items, no ```annolist.json``` | Deny |
| Without ```/admin/``` prefix | Show all items, with ```annolist.json``` | Show all items, with ```annolist.json``` | Show all items, with ```annolist.json``` | Show all items, with ```annolist.json``` | <ul><li>Deny if private</li><li>Show public items, with ```annolist.json```</li></ul> |
| *IIIF Toolkit admin menu* |
| Import form | Show | Show | Show | Deny | Deny |
| Status monitor | Show | Show | Show | Deny | Deny |
| Maintenance | Allow purging all cached content | Allow purging all cached content | Allow purging own cached content | Deny | Deny |