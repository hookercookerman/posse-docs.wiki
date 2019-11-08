## Terraform applying

GITHUB_TOKEN is not picked up from the GITHUB provider for some reason god knows why
so I hack it `default_backend_web_app` and I set the `github_webhooks_token` manually

## Things to Note

On deployment of Atlantis you need to kick a build for the code pipeline to use the Docker 
image. so you need todo a release first; And also make sure that you create the right github tokens for the user in question as well.

```zsh
#!/bin/bash

 tmate -S /tmp/tmate.sock new-session -d
tmate -S /tmp/tmate.sock wait tmate-ready
tmate -S /tmp/tmate.sock display -p '#{tmate_ssh}'
tmate -S /tmp/tmate.sock display -p '#{tmate_web}'
```

ok this script to your project 

then you can add it to a step

```yaml
workflows:
  make:	  make:
    plan:	    plan:
      steps:	      steps:
        - run: '$DIR/run-tmate.sh'
        - run: "make reset deps"	        - run: "make reset deps"
        - run: "set -o pipefail; make plan | tfmask | scenery --no-color"	        - run: "set -o pipefail; make plan | tfmask | scenery --no-color"
```