# Valiify dashboard tokens

Collection **Valiify** (modes Light and Onyx), in the Valiify Dashboard Component Library. Bind every fill, stroke, radius, gap and padding to these. Import a variable with `await figma.variables.importVariableByKeyAsync('KEY')`, then bind it (`figma.variables.setBoundVariableForPaint(paint,'color',variable)` for colours, `node.setBoundVariable('itemSpacing', variable)` for numbers).

Never create a local variable collection to stand in for these. If a value you need is missing, use the nearest token and tell the person, rather than inventing one.

## What to use for what

- Page shell: Surface/Frame behind, Surface/Paper for the sheet and the Findings panel (same colour, one raised surface).
- Text: Content/Primary for values, Content/Secondary for labels and supporting lines, Content/Tertiary or Faint for quiet meta. Never near-black hex.
- Borders: Stroke/Divider for section hairlines and most borders (weight Stroke/Thin 0.5); Stroke/Border with Stroke/Line (1px) for fields.
- Accent: Primary/Main only for selection and primary actions; Primary/Soft for selected fills. Linked row stroke uses Stroke/Micro (2px) in Primary/Main.
- Status: Approved (passed), Critical (failed), Warning (review), Neutral (info/no data). Markers come from Severity Marker, not hand-drawn shapes.
- Hover and selection fills: Action/Hover, Action/Selected.
- Tag group dots: Misc/<colour>/Dot, with Misc/<colour>/Soft and /Text when a tinted chip is approved.
- Tooltips and toasts: Inverse/Surface with Inverse/Content.

## All variables

| Variable | Type | Light / Onyx | key |
|---|---|---|---|
| Surface/Frame | Colour | #F0F3F7 / #060607 | `a4a8b310b3a8ac7254e17cc9862bfbe2acb4bb10` |
| Surface/Paper | Colour | #FFFFFF / #111113 | `508ff222d7d0f7e36303326019ed059a58ced38d` |
| Surface/Neutral | Colour | #F1F1F4 / #18181B | `62ee1af3e6e72dcc396d73ed52684a4af31c08c7` |
| Surface/Card | Colour | #FAFAFB / #18181B | `b5d1df908cf12a2cf2c9a50a2dc23a394109652f` |
| Action/Subtle | Colour | #141428 @3% / #FFFFFF @3% | `982e1e73edb0a686935305e06b56d593d56b01dc` |
| Action/Hover | Colour | #141428 @6% / #FFFFFF @5% | `ac56af879c94a4a3dfcfaa1a823d39d50f0cfec6` |
| Action/Focused | Colour | #141428 @13% / #FFFFFF @12% | `75eb5d25df0afb4d98cb83e43847bddd21d15a70` |
| Action/Selected | Colour | #141428 @8% / #FFFFFF @9% | `313da245a68a6e070b5bb3e4362a431738206ff9` |
| Content/Primary | Colour | #16161A / #DADADF | `a48d2f347df8a5f126ddea024e212b7a583748a0` |
| Content/Secondary | Colour | #5B5B68 / #9E9EA5 | `59f9089d94cdf6cd7464919a8c99ae66249461b0` |
| Content/Tertiary | Colour | #6A6A78 / #86868D | `9d6b6ea5b29b57608deedc7cfa69c95687829418` |
| Content/Faint | Colour | #C4C4CE / #525258 | `34399c6b1c8bf31e8dce2386fc8d49dc98c3f22c` |
| Content/Contrast | Colour | #FFFFFF / #111113 | `063e80427479bf0ce357eb794f887d26c4f72537` |
| Primary/Main | Colour | #1E4D8C / #7491CA | `15274979450b5eb82639f1b04be1b10c3f257a19` |
| Primary/Dark | Colour | #163A6B / #8AA5D5 | `f2fb8d18d15e2b69845f006d598e4299ecf8c0cb` |
| Primary/Pressed | Colour | →Primary/Dark | `d325471d9cac46e930501f75a924a4705b2de2b0` |
| Primary/Soft | Colour | #1E4D8C @8% / #7491CA @14% | `8852c450a6e23c4adddd69a1a72b672d14f47846` |
| Primary/Disabled | Colour | #1E4D8C @40% / #7491CA @35% | `37f39bc4bad8f94cddc7f72eaa28921decd91f3f` |
| Approved/Main | Colour | #157D61 / #79C29A | `d437dab12349fdd83e8e790e5395d2b473c7cd41` |
| Approved/Strong | Colour | #137459 / #8FD0AB | `afad844d6d2f4796ad64c8e60501117b26fe1434` |
| Approved/Soft | Colour | #1A9B78 @9% / #79C29A @14% | `6dca0eec73b4cf28213b9d0981ddc7f36cae99e4` |
| Approved/Content | Colour | →Approved/Strong | `c70833aefd1c12b70eff080cb6f394f9fe3d8154` |
| Critical/Main | Colour | #C5303C / #E36B74 | `7ced02805ea47f76aa6a1674ae2dcf2d2638d00f` |
| Critical/Strong | Colour | #BA3A44 / #EA8088 | `3863ffcc32ec496a29b40c7869187042ec5b4c27` |
| Critical/Soft | Colour | #D8434F @9% / #E36B74 @14% | `16e9927e6d1d6430df0460fcc4606741b99f5016` |
| Critical/Content | Colour | #B3363F / #EE8F96 | `5533e85afb877d040d46006e717f70142178836a` |
| Warning/Main | Colour | #C9881F / #D8A552 | `5bc30dc97e068e7d48f890b978aa0c11e42f69a1` |
| Warning/Strong | Colour | #AD751B / #E2B66A | `94f6bb3b8f34deaa78cd8eaef19fd6509a0a9460` |
| Warning/Soft | Colour | #C9881F @9% / #D8A552 @14% | `b35fb66b6f14051cd998c14e0a229d7ca7413672` |
| Warning/Content | Colour | #8B5E15 / #E6BD74 | `1c8695fea196f8a2b258a6c2aaffc256620f560b` |
| Info/Main | Colour | #4C6285 / #8FA3C9 | `b2b946c23f8d21949ad4b4a64608b29bbba6875b` |
| Info/Strong | Colour | #415472 / #A7B7D6 | `ad2573828147a89d7850a1441ef4116326d77426` |
| Info/Soft | Colour | #4C6285 @9% / #8FA3C9 @14% | `5b0ab19d981c8f9252666777a3dfd2f75d893ac1` |
| Info/Content | Colour | →Info/Main | `41aa98d66ee9a2f88255f3a0899c3961d02fb9ac` |
| Neutral/Main | Colour | #9999A6 / #6E6E76 | `4d11794c456bfa35ad304811d03f967c8b4f49f3` |
| Neutral/Strong | Colour | #4E4E59 / #A9A9AF | `a5c1a9687480ab60f2e382458e069d1f67570f79` |
| Neutral/Soft | Colour | #9999A6 @9% / #FFFFFF @7% | `6037df13eae89be4373d79dd4dac5535791aeffc` |
| Neutral/Content | Colour | #65656E / #A1A1A8 | `d1406cc401bdfb321010d78b447862e8f796a94b` |
| Secondary/Main | Colour | #5B5B68 / #9E9EA5 | `7d9e8b1776833f2020b81d4f7d87cd81fb4e3d52` |
| Secondary/Strong | Colour | #4E4E59 / #BDBDC3 | `c1ecafe2054fafb055bb833995103e20c19d907f` |
| Secondary/Soft | Colour | #8A8A95 @9% / #FFFFFF @7% | `4b5ab7dc489fd88e62917f875658802a187af988` |
| Secondary/Content | Colour | #6E6E78 / #A1A1A8 | `fbc4372e3a748fccc174be0d9940190b222b2907` |
| Secondary/Disabled | Colour | #8A8A95 @40% / #FFFFFF @25% | `69a8cca88ea0eb5e44fd7f10c25c1a08a419d42f` |
| misc/Purple | Colour | #7B5EA7 / #A68FD4 | `3a2a0fcb26789d55a95d1204c9cc45d6eeee246a` |
| Stroke/Divider | Colour | #141428 @8% / #FFFFFF @7% | `5f2ae70e247aa6c0f06d277333c70402f37761ee` |
| Stroke/Border | Colour | #141428 @13% / #FFFFFF @10% | `63db94de515fe159f2d1299ec820e0ad12d05422` |
| Stroke/Highlight | Colour | #FFFFFF @92% / #FFFFFF @6% | `5144dccba3d1e92b9a88a56aa26c6ea34f8f0d0a` |
| Stroke/Disabled | Colour | #141428 @4% / #FFFFFF @4% | `b3dabc13f0352edaebb52922a22adcc51f19755f` |
| Stroke/Thin | Number | 0.5 | `31d3ded95b842531ff63fbb1c61fa9ab4b227018` |
| Stroke/Line | Number | 1 | `dcd71c183911dd9bb456355a3a6883b6f9bc8444` |
| Stroke/Micro | Number | 2 | `cdfc760a6fed53358490120d4b4a1077a275fff5` |
| Spacing/1 | Number | 1 | `9d790637bea0d7abcbb63b2d8009ffcc206f6a9e` |
| Spacing/2 | Number | 2 | `9345d58ced576d082c9da9eb97caa985497a779b` |
| Spacing/3 | Number | 3 | `20c534129db73093e39180fb94c0c5c3f3ab02cc` |
| Spacing/4 | Number | 4 | `2a8ba4c49172e859ca0c520910d66a5b97468b74` |
| Spacing/5 | Number | 5 | `7b3071c3fe996589ba327bb9bb4e95bda7faf9fb` |
| Spacing/6 | Number | 6 | `4084b724ecfe701df6403d98232f68db06aaec43` |
| Spacing/7 | Number | 7 | `c48907335664b7f5ffdf3dec6500127f65081449` |
| Spacing/7-5 | Number | 7.5 | `e9cbf9250764602b9fa8a3c24171482244a99532` |
| Spacing/8 | Number | 8 | `bedcafa0b26b89d0af67024cad1582dd25284664` |
| Spacing/9 | Number | 9 | `d796fa1a4d66841eca55c6054f7f32b2b1966712` |
| Spacing/10 | Number | 10 | `cc1c8436d28a6bfd1e618e0c81899459b9e74b10` |
| Spacing/11 | Number | 11 | `1240b4af47dda6a7365aa0ed50e77e9fdd936b43` |
| Spacing/12 | Number | 12 | `4bb415d9fbcdb0bdbc65f89e06e926bcd198f0e5` |
| Spacing/12-5 | Number | 12.5 | `00791319a202cd7aba2963309d61dad8cbafa115` |
| Spacing/14 | Number | 14 | `e84fc13832ad87d4a16003ecd0230c61c5de4ea1` |
| Spacing/16 | Number | 16 | `fd49f9df270abae70bbb51ee00793bbeaaf69dba` |
| Spacing/20 | Number | 20 | `5b44b74923dce85c3e96c66dd9fee8661cfb1e3d` |
| Spacing/22 | Number | 22 | `c2dac495a0a2bd3ef582f1d83a63c13bebb2a426` |
| Spacing/24 | Number | 24 | `d7f540c5c4ba02e3b467abeb5417092eb0a2b2bd` |
| Spacing/28 | Number | 28 | `9114d99f8c5c7dfa2c1575589d93338626f392a8` |
| Spacing/32 | Number | 32 | `9e941efe0546cfa2ee9557345d1a6a98b083c3a8` |
| Radius/Micro | Number | 2 | `b385eca080aba18807ae9898fdde4d88e5acfbec` |
| Radius/XS | Number | 4 | `3a9c38245dbf0eca522970f705bfde9cc23fba6d` |
| Radius/SM | Number | 6 | `1f3d8f0a370eeb676213c481f106b6b812605bb3` |
| Radius/MD | Number | 8 | `f6478d1ec70e272d483edbac3139462bfa0dcb94` |
| Radius/Rounded | Number | 9999 | `d2f20bc011142dd308074d305056b089ef1556da` |
| Height/Control/XS | Number | 20 | `3563d50afa6cf65b6b28d4c1b8f3621e8bae1033` |
| Height/Control/SM | Number | 24 | `c060f9074421ac878c00fec49fc417ab958fd703` |
| Height/Control/MD | Number | 28 | `9c8df8c4f073e98629abb61d44d082fb22586e34` |
| Height/Control/LG | Number | 32 | `887b4d26346ccd551005bbf6887902f782651523` |
| Height/Control/XL | Number | 40 | `e24ca4a1bcd8f6561f69b7d1c4a91dd8d78dc095` |
| Height/Textarea/XS | Number | 64 | `2f94899c3ed4a22c5958ceb81c7fa1fb22d193a8` |
| Height/Textarea/SM | Number | 80 | `00c6c2f9cb83d6af047d82c31da1403affca90ba` |
| Height/Textarea/MD | Number | 96 | `46808e3f7181c05cfb0f9b7c7bbd8a5c47ab13ca` |
| Height/Textarea/LG | Number | 120 | `4f18f6d4b02006a081d417266383a6a14d139944` |
| Height/Textarea/XL | Number | 160 | `1c4a2643401e7cba8c00eaf6c5fe3e6d9cd83ef0` |
| Misc/Blue/Dot | Colour | #4F79C6 / #7C9BDA | `6c9446cf106d5e742fdbc41560df552b2902d996` |
| Misc/Blue/Soft | Colour | #4F79C6 @10% / #7C9BDA @16% | `bdc4773608aa2cd6d3798cf0ab75631d73c29bf6` |
| Misc/Blue/Text | Colour | #2F5596 / #A7BCE8 | `e9ddf918939bf9055bfa6fe41c83a0816b1a6ee1` |
| Misc/Indigo/Dot | Colour | #5E6AD2 / #8D95E3 | `2eecb060a83c435c3d7a1ef3976a565277281370` |
| Misc/Indigo/Soft | Colour | #5E6AD2 @10% / #8D95E3 @16% | `c3feb0e752fc71e679661a63f9419a2f8521a399` |
| Misc/Indigo/Text | Colour | #3F49A8 / #B3B8EE | `2f3aa336235fbe346a907fc6dc1e7795973f9074` |
| Misc/Violet/Dot | Colour | #7B61C9 / #A38FE0 | `3be0669867b8b30a0aadbb6436ead6d6d8a5f19d` |
| Misc/Violet/Soft | Colour | #7B61C9 @10% / #A38FE0 @16% | `e3db08f1d791ab2dcd7e4f06a5f3f9620dd236d2` |
| Misc/Violet/Text | Colour | #5A41A3 / #C4B6EC | `c9858db4800b9a99d55184bc9eea5fa2bf082a08` |
| Misc/Purple/Dot | Colour | #9358B8 / #B68BD3 | `d59ba248cb56dd6b56d7b1f12d3fbe31553c630b` |
| Misc/Purple/Soft | Colour | #9358B8 @10% / #B68BD3 @16% | `e36287fbd506f4b4110229291e02335cb6c09d18` |
| Misc/Purple/Text | Colour | #6E3A90 / #D2B3E6 | `aa224005218faf3e7b8769cf0e61e0ae25f95f0f` |
| Misc/Pink/Dot | Colour | #C25A95 / #DB8AB9 | `f58b0985b4fe99c1068712eb10dddd3518b86adb` |
| Misc/Pink/Soft | Colour | #C25A95 @10% / #DB8AB9 @16% | `66e04d9ddc0448c69dbc4f66fc5ccf644f4b18f1` |
| Misc/Pink/Text | Colour | #96376E / #EBB2D3 | `768dbca15d4de5ca1555d1602fd55b0816c8d1e2` |
| Misc/Rose/Dot | Colour | #C9566A / #E2899A | `b1a519ce767a2dfd70e44bb1a9c4780020ccaeb3` |
| Misc/Rose/Soft | Colour | #C9566A @10% / #E2899A @16% | `1c0e55b35a70c7b1d0052455b6a9c63e09947b90` |
| Misc/Rose/Text | Colour | #9C3446 / #EFB0BC | `2c2b01e1313c007d7c5c61cae362f4c3f3d362ae` |
| Misc/Red/Dot | Colour | #C94A43 / #E3796F | `1e3f0c911d194ab869366950a95968c48047daa8` |
| Misc/Red/Soft | Colour | #C94A43 @10% / #E3796F @16% | `ba7e08021cb20ff6e3e3ad969afb343ef2745427` |
| Misc/Red/Text | Colour | #9E302A / #EFA39B | `5d3ff47da3736df64c22b4f5185b64ab30c4ffd3` |
| Misc/Orange/Dot | Colour | #C46A30 / #E59A62 | `f0e9a1bb65d60c584f0ac9de269752d274e47397` |
| Misc/Orange/Soft | Colour | #C46A30 @10% / #E59A62 @16% | `cff08021af16a26937c8774ca6d1e62fc4492bda` |
| Misc/Orange/Text | Colour | #974A1A / #F0BC93 | `14ecd280dfda5c1de8755062eab6ae7c76a1190a` |
| Misc/Amber/Dot | Colour | #A97812 / #D8A552 | `9a4e23dda40c9dd275826f3a2c87535f6558b0ec` |
| Misc/Amber/Soft | Colour | #A97812 @10% / #D8A552 @16% | `4e3e0db5c463c1332c729c48de5e07181d31b9a0` |
| Misc/Amber/Text | Colour | #8B5E15 / #E6BD74 | `6d01d4d712318039a632677ecfa52f19cc3dd768` |
| Misc/Yellow/Dot | Colour | #9A8510 / #D6C258 | `10e6353bb57c4d9de8f94b22eab3fc96dad830fe` |
| Misc/Yellow/Soft | Colour | #9A8510 @10% / #D6C258 @16% | `025117b59b7cf566de8079462b84a9a248e6ae72` |
| Misc/Yellow/Text | Colour | #6B5D0C / #E6D78C | `5ef4a711aa2744826e82c473429dd690d3c9f8a4` |
| Misc/Lime/Dot | Colour | #6A8C2C / #A6C76A | `4372d30af3adc596439b69507225b12a01222d16` |
| Misc/Lime/Soft | Colour | #6A8C2C @10% / #A6C76A @16% | `c8d6a5cacf41bfb012d3b06e9de79ec5e25f7e56` |
| Misc/Lime/Text | Colour | #4E6B1A / #C6DD9C | `7a405067c2f23920c89c2f49b7e5d73d0609e107` |
| Misc/Green/Dot | Colour | #3F9A5C / #6FBF86 | `9b2ee8a806e94c9ee4e8936e1a7da6c83e05bd7b` |
| Misc/Green/Soft | Colour | #3F9A5C @10% / #6FBF86 @16% | `83f06b851299b916cdf0c3be150a874cc6ae9510` |
| Misc/Green/Text | Colour | #25703E / #9FD6AF | `fa73469667d22ecebc71f3a1a6145af646cd926d` |
| Misc/Emerald/Dot | Colour | #2E9A7C / #5FC0A2 | `61961fc8549887d2659e4954d9750ed1eded9632` |
| Misc/Emerald/Soft | Colour | #2E9A7C @10% / #5FC0A2 @16% | `3bba8ec7e62b7c1f8c17fb1c286eab7a530a6ef8` |
| Misc/Emerald/Text | Colour | #1C6E57 / #96D8C3 | `2df32b26f6acf440c2d002634345fb71648345f3` |
| Misc/Teal/Dot | Colour | #3E9590 / #63B8B1 | `4130375eb9e5112d18fc7371a3469ce3061b3608` |
| Misc/Teal/Soft | Colour | #3E9590 @10% / #63B8B1 @16% | `00eebe3008dc135c61b7d8c06020c78d8665739b` |
| Misc/Teal/Text | Colour | #24706B / #98D2CD | `4084766a16e0df97920aa1d06d7664e348d5fadc` |
| Misc/Cyan/Dot | Colour | #3A92B0 / #62B4D1 | `702347e241ebd80f4ec70b60efbe891b500a62cc` |
| Misc/Cyan/Soft | Colour | #3A92B0 @10% / #62B4D1 @16% | `14e080374aa5f3b9fa8c9ed28eecd26d372f4507` |
| Misc/Cyan/Text | Colour | #226C86 / #9AD0E3 | `468364fabfff794f015222bf5bc49b9190ff5d56` |
| Misc/Sky/Dot | Colour | #4A8FD6 / #78B0E6 | `67c5b2653ebd05f71c675edb8b15b3c544e46e91` |
| Misc/Sky/Soft | Colour | #4A8FD6 @10% / #78B0E6 @16% | `2a6aa0b6dca615660f76019355564df699887fc4` |
| Misc/Sky/Text | Colour | #2865A6 / #A9CDF0 | `94737cc7e7768dff57cf65491e8fc8fcbdb11319` |
| Misc/Slate/Dot | Colour | #6B7A90 / #95A3B8 | `02ba6ce51595523afc96d9564b7ea40dfbe7dc94` |
| Misc/Slate/Soft | Colour | #6B7A90 @10% / #95A3B8 @16% | `5582eac38846246189373e5ea1bc83c2c844851b` |
| Misc/Slate/Text | Colour | #4B576A / #BCC6D4 | `a04b938d7281cc65c02e9dad8b5884b5c0ecd03c` |
| Misc/Stone/Dot | Colour | #8A8178 / #ADA49A | `d7e251b18151b9bdbdf420c0b9ed973781507039` |
| Misc/Stone/Soft | Colour | #8A8178 @10% / #ADA49A @16% | `a9b6cde9aae424c1add8436246e2d8f055de8ef1` |
| Misc/Stone/Text | Colour | #625A52 / #CBC4BC | `8fc5d2be494a6d8c7af09a5eb31eadd3d8981993` |
| Overlay/Scrim | Colour | #0F0F1A @28% / #000000 @55% | `6986ab10446168486dc5f6f616862aab5781b483` |
| Overlay/Scrollbar | Colour | #141428 @16% / #FFFFFF @14% | `5f3b799b3b33a32f5914b2a195891c4ee3f1fddd` |
| Inverse/Surface | Colour | #16161A / #E4E4E7 | `c70d160bd83993549c65482b275a6781b21039f0` |
| Inverse/Content | Colour | #FFFFFF / #111113 | `b5c7e9585447194d888c8b59ad19332948b9a639` |
| Inverse/Muted | Colour | #FFFFFF @72% / #111113 @68% | `7e34ad807e75a81c01b5dcf44d4b2afce8610a0f` |
| Control/Knob | Colour | #FFFFFF / #DADADF | `3676443bba19204eb5ee2d9b32937f87cc33d4fa` |
