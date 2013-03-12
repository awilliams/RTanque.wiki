Post the gist ids of bots you'd like to share below. Just the id is needed (eg: `fce7a9c823e49ead39e9`). 

They can then be downloaded from the command line using:

    bundle exec rtanque get_gist <gist id>

***

* [5146511](https://gist.github.com/ronald/5146511)
  * Rort1: simply moves around (on course NE, SE, SW, NE) and fires like sample bot Seek&Destroy
  * Rort2: Rort1 but sometimes hits moving targets
  * Rort3: Rort2 but moves different (tries to avoid reflex angle)
  * All Rorts: Rort1 ignores other Rort1s, Rort2 ignores other Rort2s - unless you press "f" for friendly fire