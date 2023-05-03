# [The Faded Parsons Element](https://github.com/ace-lab/faded-parsons-element)
This repository contains the Berkeley Faded Parson's element and is designed to be used as a submodule. 

***Looking for [element details](https://github.com/ace-lab/faded-parsons-element/wiki/The-%60pl-faded-parsons%60-element)? [how to setup for development](https://github.com/ace-lab/faded-parsons-element/wiki/Setup)? [how to generate questions](https://github.com/ace-lab/faded-parsons-element/wiki/Question-Generation)?***

## Adding to Your Projects

This command will add the element to your project in the **properly-named** directory for PrairieLearn to use this element.
``` bash
git submodule add https://github.com/ace-lab/faded-parsons-element.git ./elements/pl-faded-parsons/
```

The main branch is the most recent public release.

## Pulling Changes into Your Projects

As detailed [in the "Working on a Project with Submodules" section of the git book](https://git-scm.com/book/en/v2/Git-Tools-Submodules), pulling must be done with a different command.

From the top-level of your directory run:
``` bash
git submodule update --remote ./elements/pl-faded-parsons/
```

----

The element is based on the work of [Nathaniel
Weinman](https://www.cs.berkeley.edu/~nweinman) at UC Berkeley. With contributions
from:
- Logan Caraco [gh](https://www.github.com/SybelBlue)
- Nelson Lojo  [gh](https://www.github.com/nelson-lojo)

See the pages on the right for more information on using the element.
