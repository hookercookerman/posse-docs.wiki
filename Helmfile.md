I think it would be sweet in principal to have the helmfile sync --delete feature, but for all the aforementioned arguments struggle to see how it would work sanely with selectors or without shared state. It feels very dangerous. One possibility is to make --delete mutually exclusive with --selectors; that is, you cannot use it with selectors.

We have dozens of services in our helmfiles. It's become more of a "linux distribution" of cloud native apps for kubernetes. We use helmfile --selector chart=grafana sync just the way you would do something like apt-get install grafana on a classic linux distro.

Other ideas: (not well thought out)

introduce a new verb called upsert which works like the current sync command but does (upgrades and installs). Then repurpose sync to work the way others have suggested.
treat --delete like a --selector, but for charts that should be deleted.
helmfile --delete install=false sync 
combination of the above two suggestions...
helmfile --upsert install=true --delete install=false sync


### Current Problems with these helmfiles

1. I dont know what selector I can and cannot use!!! are these actual lables from the helmfiles!
2. The sync of the repos is very slow; and does a sync for each helmfile for all its dependencies.
3. Each one goes `Adding repo stable https://kubernetes-charts.storage.googleapis.com/`
4. Possible to add local one first of these ?? 