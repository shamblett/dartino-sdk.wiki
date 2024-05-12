<!---
Copyright (c) 2015, the Dartino project authors. Please see the AUTHORS file
for details. All rights reserved. Use of this source code is governed by a
BSD-style license that can be found in the LICENSE.md file.
-->
## Audience

This document is intended for developers of Dartino, not developers that use
Dartino.

## Terse overview

* Create a new action in [actions.dart](https://github.com/dartino/sdk/blob/master/pkg/dartino_compiler/lib/src/verbs/actions.dart)

* Always use `x-` prefix for new verbs that haven't been through UX review

* If you need a new target, modify [SentenceParser.internalParseTarget](https://github.com/dartino/sdk/blob/master/pkg/dartino_compiler/lib/src/hub/sentence_parser.dart)

* Add diagnostic messages to [messages.dart](https://github.com/dartino/sdk/blob/master/pkg/dartino_compiler/lib/src/messages.dart) and testable examples of the diagnostics to [message_examples.dart](https://github.com/dartino/sdk/blob/master/pkg/dartino_compiler/lib/src/message_examples.dart)

* The [run](https://github.com/dartino/sdk/blob/master/pkg/dartino_compiler/lib/src/verbs/run_verb.dart) verb is a great starting template for starting a new verb/action

* Yes, please add another top-level method to [developer.dart](https://github.com/dartino/sdk/blob/master/pkg/dartino_compiler/lib/src/worker/developer.dart). We want this to eventually into a programatic API for Dartino.
