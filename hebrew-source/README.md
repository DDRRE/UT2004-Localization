# Hebrew localization source archive

This branch intentionally keeps the logical-order Hebrew MASTER separate from the game-ready `het/` files submitted upstream.

- `UT2004-het-80a388f-MASTER.zip`: all 172 editable logical-order Hebrew localization files, byte-for-byte as validated.
- `UT2004-het-80a388f-BUILD.zip`: complete MASTER and RUNTIME directories, original v40 converter, source-anchored formatting rules, reproducible build wrapper, validation manifest, audit and displaced-source archive.

Extract the BUILD ZIP, edit MASTER, run `python build_runtime.py`, then `python validate_build.py --allow-updated-translations`. Only generated RUNTIME files are intended for installation/upstream. Do not deploy the logical-order MASTER into the game.

Based on OldUnreal/UT2004-Localization `80a388fb979b17c987a2db8cbb5ae8d60447fcb7` and the [original Hebrew localization build workflow](https://github.com/OldUnreal/UT2004Patches/issues/379#issuecomment-4071634033).

Structural and exact regeneration checks passed; in-game visual testing is outstanding.
