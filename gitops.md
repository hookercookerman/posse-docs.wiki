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