## Flexget Installation

 * Requires Python v2.6-2.7 and the git client
 * This where we develop

To checkout the source code, use the command:
```
git clone https://github.com/Flexget/Flexget.git ~/flexget-dev
```
(You can use whatever you like in place of ~/flexget-dev)

After checkout is complete, you need to initialize the environment.

Make sure the python command uses python 2.6 - 2.7. On some systems this may be, for example, `python2.7` or `python27`.  To check the default version run, `python -V`

If you're running Python v2.6 or v2.7, continue with:
```
cd ~/flexget-dev/
python bootstrap.py
```

Once the bootstrap is completed you'll have FlexGet installed in a virtualenv.

You can execute FlexGet via, `~/flexget-dev/bin/flexget`

The experimental web-based UI can be launched with, `~/flexget-dev/bin/flexget-webui`

## Become a contributor

If you're interested improving FlexGet or maintaining (new) plugins, please read [our contribute page](http://flexget.com/wiki/Contribute)
