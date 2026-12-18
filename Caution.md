The short version is the Caution box in the [README](https://github.com/PaulTizzone/droptrace#readme). This page has the detail.

## Use at your own risk

- DropTrace is released under the [GNU GPL, version 3 or later](https://github.com/PaulTizzone/droptrace/blob/main/LICENSE) ([notice](https://github.com/PaulTizzone/droptrace/blob/main/NOTICE)): anyone may use, copy, change or redistribute it, for any purpose, and anyone who passes on a copy, changed or not, must pass on its source under the same licence. v0.7.2-beta and earlier were released under the MIT licence.
- It comes with **no warranty of any kind**. The repository owner takes no responsibility for any problems, damage or loss that come from using it.
- Review the code yourself before you deploy it, especially anything that runs as root or administrator (the service, the installers, the helper that saves settings).
- The code was written entirely by AI and reviewed only by AI (other instances of Claude, and Gemini). No person has reviewed it line by line.
- Try it somewhere that doesn't matter first. It's tested on five systems only: [Testing status](https://github.com/PaulTizzone/droptrace/blob/main/docs/testing.md).

## Security baselines it doesn't fully meet

DropTrace is a free project, built and maintained at no cost, and its owner can't justify spending money on it. Some controls that cybersecurity baselines expect are paid for:

- a code-signing certificate (releases are signed with a checksum signature, but aren't Authenticode-signed: [#17](https://github.com/PaulTizzone/droptrace/issues/17));
- an independent security audit or penetration test;
- a professional code review.

So DropTrace doesn't meet every common baseline, including parts of the ASD's Essential Eight. [Security baselines](Security-Baselines) lists which baselines and controls it meets, which it doesn't, and any workaround.
