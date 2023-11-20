| **Name:**         | collectd-solusvm-bw.sh plugin                  |
| ----------------- | ---------------------------------------------- |
| **Type:**         | read                                           |
| **Callbacks:**    | *n/a*                                          |
| **Status:**       | external                                       |
| **FirstVersion:** | *n/a*                                          |
| **Copyright:**    | *2016* Fredrik Lundhag                         |
| **License:**      | MIT License                                    |
| **Manpage:**      | *n/a*                                          |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink") |

**[collectd-solusvm-bw.sh](https://gist.github.com/joltcan/718653fe18cf431612895b7c5a86f74b#file-collectd-solusvm-bw-sh)** is a shell script which read bandwidth statistics from *SolusVM*, a common platform for VPS providers. The script requires the [Exec plugin](Plugin-Exec "wikilink"), [curl](http://curl.haxx.se/) and grep with -P *(--perl-regexp* support) to run and was written by *Fredrik Lundhag*.

## Synopsis

To use this script, do the following:

  - Download or copy the gist [collectd-solusvm-bw.sh](https://gist.github.com/joltcan/718653fe18cf431612895b7c5a86f74b#file-collectd-solusvm-bw-sh) from GitHub into /etc/collectd.
  - Enable API in the VPS SolusVM control panel, then copy your API key + hash and put them into the script together with the path to the API.
  - I recommend you to run the script manually first to make sure that the output looks correct and that the API URL works.
  - Add the section below the configuration of the [Exec plugin](Plugin-Exec "wikilink"):

<!-- end list -->

```
 LoadPlugin exec
 <Plugin exec>
     Exec <user>[:group] "/etc/collectd/collectd-solusvm-bw.sh"
 </Plugin>
```

## Example graphs

![Collectd-Solus-bw.png](Collectd-Solus-bw.png "Collectd-Solus-bw.png")

## Dependencies

  - [Plugin-Exec](Plugin-Exec "wikilink")
  - Bash
  - grep (with -P, --perl-regexp support)
  - [curl](https://curl.haxx.se/)

## See also

  - [SolusVM documentation](https://documentation.solusvm.com/display/DOCS/Functions)
