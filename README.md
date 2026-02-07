# UTILITIES

A few scattered, little utility I've laying around my disks

## Merge PDF

I have a automatic feed scanner that only handle single sided paper.
This little utility allows to combine two files that contains, one
the front pages and one the back pages in reverse order (that's how
I scan my documents).

## Web Merge PDF

I took the logic from the utility above and packaged it as a web
application. It includes a `docker-compose` configuration specifically
designed to be deployed on a Tailscale network (Tailnet), so I can
merge my scans securely from any device on my private mesh without
needing the command line.

## Stocks

Process Morgan Stanley vesting documents to extract details and
organize the reports renaming the files.

## ADB Multicap

A robust bash script to capture screenshots from all connected
Android devices at once. It handles multiple displays (like foldables
or external monitors), sanitizes filenames, and fails gracefully if
a device is locked or busy. It saves me from typing
`adb exec-out screencap` manually a many times a day.

---

## License

MIT License

Copyright (c) 2024 Pietro F. Maggi

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
