# Electronic Ouija Board

![The ouija board asking Sonya to respond to a question](screenshot.png)

An electronic ouija board for DOS that my cousin Victor Bravo and I wrote in 1991, in C with
Borland's compiler, as a better version of an ouija program called *Wizard* that was going
around at the time. It "possesses" your computer, introduces a wandering soul, and answers
any question you ask it politely. The person at the keyboard writes the answers in secret:
press `.` while typing "Sonya, please respond to the following question" and whatever you type
becomes the answer, while the screen keeps showing the polite sentence.

- `ouijaen.exe`, `ouijasp.exe`: the English and Spanish builds (2002 rebuild).
- `english/`, `spanish/`: their sources, plus the helpers that generated its quotes and souls.

## Run it

With [DOSBox Staging](https://www.dosbox-staging.org): `dosbox ouijaen.exe`.

## Read more

[Electronic Ouija Board](https://kronuz.github.io/projects/early-work/ouija/) on my blog.

Part of my [early work](https://kronuz.github.io/projects/early-work/), the projects from my first website, recovered from an old backup.

Released under the MIT license, see `LICENSE`.
