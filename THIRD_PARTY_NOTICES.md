# Third-party notices

## C3 VS Code snippets

- Source: <https://github.com/c3lang/vscode-c3.git>
- Source commit: `c84656cb57c9caa36fa4d8d400cab18307d06088`
- License: MIT License
- Copyright: `Copyright (c) 2024 C3 Language`

Several snippet bodies in `snippets/c3.json` were adapted from the upstream VS Code extension. Adapted prefixes include `struct`, `array`, `fn`, `cfunction`, `var`, `vassign`, `vnoinit`, `alias`, `typedef`, `excuse`, `constset`, `module`, `switch`, `if`, `elsif`, `else`, `case`, `for`, `foreach`, and the upstream `do` loop was expanded into `do-while`. The bodies were reformatted for the Zed snippet schema: array prefixes were converted to scalar prefixes, placeholders were checked against the current Zed snippet format, and additional C3 constructs were added. Later compile-time, optional, macro, and contract snippets follow current C3 documentation patterns rather than upstream VS Code snippet bodies.

### MIT permission notice

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
