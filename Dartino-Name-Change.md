<!---
Copyright (c) 2016, the Dartino project authors. Please see the AUTHORS file
for details. All rights reserved. Use of this source code is governed by a
BSD-style license that can be found in the LICENSE.md file.
-->

# How to update old name "Fletch" checkout to "Dartino"

If you want to keep your old git repository (for example, because it has
yet-to-be-comitted CLs):

1. `mkdir dartino`
2. `cd dartino`
3. `gclient config git@github.com:dartino/sdk.git`
4. Edit .gclient file to say:
  * `"Manged": False,`
5. <code>mv **OLD\_FLETCH\_PATH**/fletch sdk</code>
6. `cd sdk`
7. `git remote set-url origin git@github.com:dartino/sdk.git`
8. `cd ..`
9. Optionally copy `wiki`. This is only necessary if you have changes you want
to preserve in the "wiki" directory:
  1. `mv OLD_FLETCH_PATH/wiki wiki`
  2. `cd wiki`
  3. `git remote set-url origin git@github.com:dartino/sdk.wiki.git`
  4. `cd ..`
  5. Edit .gclient to have this line in custom_deps:
    * `"wiki": None,`
10. `gclient sync`
