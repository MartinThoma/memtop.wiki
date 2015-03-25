1.  summary Displays memory consumption of processes in easy to read
    way.

Introduction
============

Intended to help you to analyse and understand \*system memory
utilization\* of your linux box and check \*memory consumption of
processes\* running there. It is intended to run in long-period
iterations to let you see changes in overall memory utilization and
consumption of individual processes.

To simplify analysis it can create a log file and here you can also
donwload a simple script to generate graphs from it.

Typical situation is when you need to reduce RAM usage of your box or
you want to monitor your system for longer period of time to \*identify
misbehaving applications\*.

The script calculates amount of private/writeable for each process
(using /proc/\$PID/maps files) and prints biggest ones. It
completely \*ignores private/non-writeable and shared memory\*. The
reasons are:

` * shared memory is hard to interpret and at the end you still can not say 'how much memory is proces x taking'.`\
` * when tracking memory use of a process over time, private/writeable memory is most iteresting portion of process's memory use. Memtop will help you to find out how it changes over time. Also keep in mind that problems like memory leaks will be shown just in this number...`\
` * private/writeable memory is supposed to be an amount that will be freed in 'memory' (here the term includes both: RAM and swap) when process terminates`\
` * there are other tools to show this kind of info (shared memory use), so there is no need to have it included also here`

In addition to pure listing of processes and their memory use, it can
track memory use in general way and help you identify periods when your
system is short of RAM and how bad it is. For more info, scroll down to
“Overall system memory utilization info” section.

\

Example of output
-----------------

One example is better then ten lines of description {{{

`  PID |   private/writ. mem |command                                                       10 Apr 11:30:22`\
`      |  current |  change  |(might be truncated)                                         (waiting 1 min.)`\
`18005 | 400.9 MB |    +     |/opt/firefox-10/firefox                                                      `\
` 8530 |  91.0 MB |          |/usr/lib/virtualbox/VirtualBox --comment ArchLin --startvm 7ed0ed70-e8c6-4b8a`\
` 3187 |  69.4 MB |          |tea                                                                          `\
` 2663 |  57.6 MB |          |xfce4-terminal                                                               `\
`30024 |  55.6 MB |          |/usr/lib/openoffice/program/soffice.bin -writer -splash-pipe=5               `\
` 2724 |  51.3 MB |          |geany                                                                        `\
`18253 |  47.8 MB |          |/opt/firefox-10/plugin-container /usr/lib/flashplayer-mozilla/libflashplayer.`\
` 1726 |  26.7 MB |          |/usr/bin/X :0 -audit 0 -auth /var/lib/gdm/:0.Xauth -nolisten tcp vt7         `\
` 1578 |  24.`