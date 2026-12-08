# Short App library (applicant side)

Use this library only for applicant-facing screens: the application flows (consumer, business, loan, card), the member portal, and anything an applicant signs or uploads on their phone or browser. Never mix it with the dashboard library in one frame. The dashboard design methodology does not govern these screens; the companion Short App methodology does, so ask the person for it if it is not attached.

- Figma file: https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library (file key `PA5pr1Q8KLfbjTxdAbFm0V`)
- Library name in search results: **Short app library**
- Library key: `lk-79c9c5fd6c13537689f8c4a227d51573dd9d9aac68f9314cc81a1aa78a46402097f9e49ca2401c08413f89b60cffc77aa9db0833d23bc0aa5a4e4b9a35635666`
- Code: `@valiify/shortapp-ui` on npm (classes `va-`, utilities `va:`, tokens unprefixed `--color-*`).
- Brand: crimson Primary/Primary #A6192E on warm paper backgrounds, Inter with JetBrains Mono for figures. One mode (no Onyx).
- Field errors use the amber Warning ramp; destructive actions use the Error ramp.
- Tap areas: 24px minimum, 44px on touch, extended in code rather than by padding.
- Icons: the same Lucide set as the dashboard, on the library's Icons page; search by Lucide name scoped to this library key.

## Components

| Component | type | key | Use | Properties |
|---|---|---|---|---|
| [Button](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=1-218) | set | `59ca818e0e74d6a59847459225600b0e6357d774` | All applicant buttons. | Appearance: Standard|Utility; Style: Primary|Secondary|Text|Rounded|Link; Size: MD|SM|XS; State: Default|Hover|Pressed|Focus|Disabled|Loading; icons |
| [icon button](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=1-429) | set | `376a2421ade2e798431869598f0dfea0676fa9e5` | Icon-only actions. | Type: Icon Only|State; Size: md|sm; Subtle; Hover; Pressed |
| [Plain Text Field](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=1-291) | set | `84cb29114c1f3570ba210e4b98e22341bbd6156c` | Single-line field. | Field Title; Helper; icons; Filled; Hover; Focus; Error; Disabled |
| [Address Super entry](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=281-4634) | set | `cce028465ef4178563099119e2f3714a14b9ab6a` | Address entry with lookup. | as Plain Text Field |
| [Text Area Field](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=199-12523) | set | `063d0d846ac44bbde5b253a6fc88d0ce0d14ab4b` | Multi-line field. | as Plain Text Field |
| [Dropdown Field](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=1-358) | set | `8a544aa69a91f28dc4f22dc75e17c97c3e3c40d4` | Select field. | Field Title; Helper; Filled; Hover; Focus; Error; Disabled |
| [Dropdown List](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=1-480) | set | `b485b8c994660e872200bd696e88cc929cc90fb0` | Options list for a dropdown. | Size: md|sm |
| [Radio Fields](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=123-6059) | set | `047c6eebed3362d6e4e1e4d20b9bb60f4a008525` | Radio group field. | Field Title; Helper; Error; Disabled |
| [Radio field](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=123-6056) | c | `7173e7f1c549d8d65f374fa80f5424bbee780598` | One radio option row. |  |
| [Radio](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=1-419) | set | `4864ec72d7f83cb009f2b89b2d663b7643cfc613` | Radio control (24px min tap, 44px on touch). | Active; Hover; Pressed; Disabled; Focus |
| [Checkbox](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=1-424) | set | `0b29796d288514e3c4f0c0143f736448a70fdd40` | Checkbox control. | Active; Hover; Pressed; Disabled; Focus |
| [Switch](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=1-446) | set | `9df68561db12d426d73c8844256db103ec3e0be9` | Switch control. | Active; Hover; Disabled; Focus |
| [Box action](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=199-12990) | set | `052d9c7ca353742011f4bbcd843d36738ed4c39f` | Boxed checkbox/switch row. | Type: Checkbox|Switch; Hover; Active; Disabled |
| [Disclaimer container](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=1-451) | set | `c56c22ef00c61feae3e15c865379e7c7e2f1760d` | Disclosure/consent block. | Active; Indented |
| [Layer field](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=199-12686) | set | `6b44d89c4898329775496faf3ee9c125bb667aad` | Field wrapper for layered forms. | Type: Area|Field|Select|Radio|Text|Switch|Address |
| [OTP field](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=815-9211) | set | `91531b71d193ae2f66a1f9bf82099581ef2a0090` | Six-digit verification code. | State: Empty|Focused|Filled|Error|Disabled; Label; Helper; Error message |
| [OTP / Digit cell](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=824-4856) | set | `879fb8e67bd999d3ad73423c07e74200e537f587` | One OTP cell. | Digit; State |
| [Text Selector](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=1-489) | set | `c2ea38b8ba187c81694606786f2d4ddded45645b` | Language selector. | Language; Mobile; open; Hover; Active |
| [Card](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=9-367) | set | `a474a3ed51d0b2802206eadb5d7884b2b1eb4216` | Selectable card. | Subtitle; icon; Radio; Hover; Pressed; Focus |
| [List Item](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=786-6869) | set | `f1ca609709e8522df442c42dca81123b9abe2ec5` | List row. Critical uses the Error ramp; amber stays for field errors. | Size: sm|md|LG; Selected; Last Item; Critical; Hover |
| [Table Cell](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=601-5851) | set | `1df97c4d7a822116b5c16b07efd7173ea30d3e89` | Table cells. | Type: Header|Text|Avatar|Money|Icon|Select|Entry|Checkbox|Badge|Action|Date|Number; State |
| [Avatar](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=23-670) | set | `72bbd397264cb9f1c29c11e49aef194a2ef4aebc` | Avatar. | Size: MD|SM; Feint |
| [User](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=23-768) | set | `761b6baa73f56474e25278ce64689a3524d2b75e` | User chip. | Hover |
| [Owner](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=261-13225) | set | `e80b57e9b8dbed02708c008637eb59253fb5329f` | Owner entry. | Type: company|individual|Add |
| [Owner Container](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=274-258) | set | `983ec6e162c5af733060712fd0e9587fba1807f1` | Owner card container. | Type: Company|Person; Tag |
| [Tabs](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=23-825) | set | `c1146126ebba48221868762bd46c93ffb43b2f6d` | Applicant tabs. | Type: Portal|Application; Hover; Active; Focus |
| [Header](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=550-7507) | set | `190450ac1182bceea17f14b0ca7e0a218b58dc22` | Applicant header. | Platform: Web|Mobile |
| [Application Status](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=64-4623) | set | `73643440eca44c6affef88f25e695fdb31ad2243` | Application status indicator. | Active |
| [Action](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=71-848) | set | `2ac91a4b23e7581c7be0dca335edbc1555a20934` | Portal to-do action (requests, signing). | Pending; Done; Badge |
| [Upload](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=778-6949) | set | `5b6b74c453c23742358d901016f1970d9012d50b` | File upload. | Expanded; Completed |
| [Badge](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=28-507) | c | `c77db9b99f10b2a9be6625766705da86d8415367` | Badge. |  |
| [tooltip](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=582-9178) | c | `4afb06c1257392e1cb35eed5dd714c9376106d71` | Tooltip. |  |
| [Toast](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=582-9325) | set | `51237d43f003a9dfa938ec2a1302851065376a53` | Toasts. | Type: success|error|info; Style: Full|Simple |
| [Modal](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=557-5127) | set | `26dc56f8993003dba99f3784eaf4286ebbb73b84` | Every applicant dialog starts from this. | Type: Destructive|Neutral|Success; Title; Description; Show Notice |
| [Skeleton](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=525-4650) | set | `98247ea93bd80c3aa6ddfb811967645030829e75` | Loading placeholders. | Type: Text|Heading|Circle|Rectangle|Button|Input|TextArea|Card|Switch|Checkbox|Badge|ListItem|Tab|Avatar|Dropdown|Radio |

## Text styles

| Style | key | Font |
|---|---|---|
| Display & Title/Large | `188b9ff35b85ace62f8c71f0d7003a92265e4fb2` | Inter Medium 30 |
| Display & Title/Default | `d9cf6c7c6b299b7434bd224e5bdc6ca3a005c0b1` | Inter Medium 28 |
| Display & Title/Title | `b1db1183f7dfc35d3184d0ad6aca090de3103de6` | Inter Medium 24 |
| Display & Title/Next | `742060a7a65b1f51d8e877f9bd0a36a2556a2cfe` | Inter Semi Bold 19 |
| Display & Title/Medium | `845f5dd3609d20722722724c71ba1ae99b1882de` | Inter Medium 16 |
| Body & Supporting/Lead & Subtitle | `170a493ab60c8b4978ce296191c3c33246fdc32e` | Inter Medium 16 |
| Body & Supporting/Input | `4f91e60a64474e1fc298603a058713164911851c` | Inter Regular 16 |
| Body & Supporting/Default | `0a16daa69bbcec61901e0e71c32d37c65246baa1` | Inter Regular 15 |
| Body & Supporting/Content | `a6abdda7f83d9416cae6b9d5fb29920d5c28472a` | Inter Regular 13 |
| Body & Supporting/Help & Caption | `622208dd55b36083a050a77551b33e87f086fad9` | Inter Regular 12 |
| Labels, links & UI/Default | `b3d21dc72a96fa07fbe0aa97ebe0d56cbaf9692b` | Inter Regular 14 |
| Labels, links & UI/Strong | `296dddeb94221431386b453ae0c56a56b9e8fa8a` | Inter Medium 14 |
| Labels, links & UI/Field Label | `fc22057aeaf46e46af563fca94c82ab1c44f1cff` | Inter Medium 13 |
| Labels, links & UI/Button Label | `db8df2e3cd098fd1404e19ab1dd182ddf3add56d` | Inter Semi Bold 14 |
| Labels, links & UI/Link | `22c4f08ab127442292ce3ef28eb3d1d25ca2f13f` | Inter Regular 14 |
| Labels, links & UI/Eyebrow | `03b44dc216fe06f5c5a3a97071236050a1853fb3` | Inter Semi Bold 11 |
| Labels, links & UI/Tag & Pill | `ff9ec7e0b1741554a263bb697bd4b71839ef38d1` | Inter Semi Bold 11 |
| Labels, links & UI/Time stamp | `0888a6505c8c46652b8d60f34fa4cdb6a0cbd53d` | Inter Regular 12 |
| Labels, links & UI/Micro-Label | `53236e612146adc06729d78ba09e0f89d418af6f` | Inter Semi Bold 9 |
| Labels, links & UI/Data Key | `d133b33cd29d27b6af8c660df3f6410661795e16` | Inter Semi Bold 9 |
| Labels, links & UI/Lockup and wordmark | `fffb9a1ccdec42cb9bc5d04f38010a73a897c7b8` | Inter Semi Bold 15 |
| Labels, links & UI/Lockup & Tagline | `b309c8a0142b3adcef5fe69fb9f58c27c3bcfee5` | Inter Medium 9 |
| Metric/Large | `564f9e03c41a5eba1c4da4d533ebe4f6effcc9a8` | Inter Medium 30 |
| Metric/Medium | `1038d9b8896db09afcc6aa2fbf92c87b2d2e71ee` | Inter Medium 26 |
| Metric/Small | `9dbbf9382d711976322805e27eabd0b9a2f6e9d0` | Inter Medium 20 |
| Metric/Mono 24 | `b4f2b596074878ee1f91f904a930393786708bb5` | JetBrains Mono Medium 24 |
| Metric/Mono 20 | `baf7f9332c0b82926c6264368bc29ad1f3d36db7` | JetBrains Mono Medium 20 |

## Effect styles

| Style | key |
|---|---|
| Primary Ring | `8147e8f1414e151f38463bb3b0857887e42104ad` |
| Basic Drop Shadow | `e4e1db258a03abe2703e3cba43a880e583275d76` |
| Focus Ring | `44dfc71121791f728bbd82c79bc0a37e5cbc1ca4` |

## Variables (Collection 1, single mode)

| Variable | Type | Value | key |
|---|---|---|---|
| Text/Primary | Colour | #1A1A1A | `fd14e4a7dc97051a87d365d0321ccced30c890b7` |
| Text/Secondary | Colour | #54565B | `37861a44fe043dce500558abcfa6d8cfc720e468` |
| Text/Tertiary | Colour | #6F7276 | `f691ab8a0177420803bf896577c266435aff0ab6` |
| Text/Hint | Colour | #8E9195 | `596fe54d80300aadf09e330ce6d06cd7d4c84634` |
| Text/Contrast | Colour | #FFFFFF | `958f4c11f30016c45edacb07b3a8e4a76e394cd5` |
| Action/Hover | Colour | #1A1A1A @4% | `4321d3dc2e696e4f39f74450081b8a536c918472` |
| Action/Pressed | Colour | #1A1A1A @8% | `cf4f51f70e787802895b7690484b315c56ad55b4` |
| Action/Focused | Colour | #1A1A1A @10% | `8b4cbfebfc89110c8cf4a4b228bf47df32739c73` |
| Action/Active | Colour | #1A1A1A @8% | `525af22295035317970ba083dcf282631677f475` |
| BG/Paper | Colour | #FFFDFB | `2de79b52c15aa082538769eda43c673ee7e0b2df` |
| BG/App Page | Colour | #FAFAF9 | `7f01b52003765ee93ab943a14f97e74b56599e66` |
| BG/Page | Colour | #FDF8F5 | `21dceb32f74982550c504ed9fb344d0a34024a72` |
| BG/Card | Colour | #F1F0EE | `bcff13dc2c6cbe24084f73cf81ecbc46b3d12efa` |
| BG/Contrast | Colour | #1A1A1A | `ac1f41fd703450a167e1057e919210d3a6a0d768` |
| BG/Skeleton | Colour | #E4E7EB | `3564e34a86ee414c16125bc7525507a2843c6a55` |
| Stroke/Divider | Colour | #1A1A1A @11% | `766ac9f982f4095295bd45606a12323fc5acfec3` |
| Stroke/Border | Colour | #1A1A1A @17% | `5c6429c8877fb711921f36d4abe48c92f63c2618` |
| Stroke/Hover | Colour | #1A1A1A @56% | `e51904480c37ae4290ffb21ba6f9dd3fe49574e8` |
| Primary/Primary | Colour | #A6192E | `1fd0702650950d5663de405d6d24591e2b52696b` |
| Primary/Hover | Colour | #951328 | `f4658afc694c924b91676da796281937c640365b` |
| Primary/Text | Colour | #A6192E | `b139aeaa0194151bb0540f8a1f519d4e3a882d74` |
| Primary/Focus | Colour | #850E22 | `6cc65bccb49c367675a732ac337efc2e0a437c79` |
| Primary/Ring | Colour | #A6192E @22% | `1cb81e74161c67e9683f70008ea76b289af105c3` |
| Primary/Track | Colour | #A6192E @14% | `eed92f93d461152120e9d3b92abcb40642c49f82` |
| Primary/BG | Colour | #A6192E @6% | `a46d860b1888f791d5c92a32e9a3151c4773f1a2` |
| Primary/Disabled | Colour | #A6192E @30% | `ea061cb88f0e30ddfa601fa1f5506e77f77709d0` |
| Error/Base | Colour | #C0362C | `5f14c4da119428f31f8958058f635edb3b28f44c` |
| Error/Text | Colour | #C0362C | `11d79d97502ae00ccd77bc283d33bbb2828caee2` |
| Error/BG | Colour | #C0362C @8% | `073fb7e0d69de607737662b365fe792cae2d83ac` |
| Error/Ring | Colour | #C0362C @22% | `08fe407c336310d38c078719cd49d46861c446d8` |
| Error/Stroke | Colour | #C0362C @30% | `a10b45e3ad6d4cbf67042fb926d83a9dbf768199` |
| Error/Stroke - Hover | Colour | #C0362C @45% | `a2838f713ef32bc0dccadd8aeab352be89a4e6d6` |
| Success/Base | Colour | #2E6E4E | `1f9ab50b642eb0fc35bde87785d58bc35a453b37` |
| Success/Text | Colour | #2E6E4E | `823b350d98a687002180aa0d70f3cd0c1e9e1119` |
| Success/BG | Colour | #2E6E4E @8% | `00d9b1ebd84d8a66a90b838208b711b47bdefda5` |
| Success/Ring | Colour | #2E6E4E @22% | `976d6b789667106dbd54269f8fced7fd62eaed5e` |
| Success/Stroke | Colour | #2E6E4E @30% | `b506e7019df97fb28323f6f536f9715906ba2a88` |
| Success/Stroke - Hover | Colour | #2E6E4E @45% | `28b4973b81b61d1a53e69ee9da0f1d81d4c952b7` |
| Warning/Base | Colour | #B4791C | `73d3972565e1e9e736f65bc9df3f74ebf7d148b7` |
| Warning/Text | Colour | #8B5D16 | `12abb81ec839c1a33a50da28597cf6d2b609f924` |
| Warning/BG | Colour | #B4791C @8% | `a0a8e78a7b56611244e830c95abad7a0a8c70ab3` |
| Warning/Ring | Colour | #B4791C @22% | `c27816d2baece7f5e884f9a3c4bd6041a2b085ec` |
| Warning/Stroke | Colour | #B4791C @30% | `e352ee1ab59d34e2cbff929e0314442f1195c099` |
| Warning/Stroke - Hover | Colour | #B4791C @45% | `b74c481c245abca0f00bf9b5d483441e3df7ec60` |
| Info/Base | Colour | #1B4E8B | `1223827cc53cceb624aebe74b85552e928ee8010` |
| Info/Text | Colour | #1B4E8B | `3216973c601d726ab3b7f3d031da5c50abd6a875` |
| Info/BG | Colour | #1B4E8B @8% | `ebd043e2aae53526f6b2a7f90bbf807db1435371` |
| Info/Ring | Colour | #1B4E8B @22% | `965aee9ba830d50ff51fd46b7dc5fc526987bba4` |
| Info/Stroke | Colour | #1B4E8B @30% | `995b29771f22c49d36b6396eb3ed67a586466c96` |
| Info/Stroke - Hover | Colour | #1B4E8B @45% | `2ce5a990286fefe6dc588ad2be6aa15dff65afc1` |
| Neutral/Base | Colour | #6F7276 | `48b4d154eb2e1b126d15b19357efb6b6081ecd85` |
| Neutral/Hover | Colour | #484B4F | `052cab13f406131c84384d1177577c5205c06a0d` |
| Neutral/Pressed | Colour | #2E3134 | `6f93ae810fc3ff51b8bb2af6908f9be8e75a21bc` |
| Neutral/Text | Colour | #585B5F | `8ee213cc0662e43e449745a59e6dc1285931c13a` |
| Neutral/BG | Colour | #6F7276 @8% | `e3137fda78fe85c046c0c97399c55ef7cddaa239` |
| Neutral/Ring | Colour | #6F7276 @22% | `4f2bc342d8c8450287977a0558e4aa369eb56805` |
| Neutral/Stroke | Colour | #6F7276 @30% | `25335a00faa452248209616313267b620f208ef2` |
| Neutral/Stroke - Hover | Colour | #6F7276 @45% | `043e948eb9c8b1dd3d60e2df677ecf24159e7364` |
| Neutral/Disabled | Colour | #6F7276 @60% | `a5ba51124050cc5b36a7b2c92ebe67a55707e084` |
| Spacing/2 | Number | 2 | `dd4f014a199cd35e77a55a48c363a4e4df0cb381` |
| Spacing/4 | Number | 4 | `e03bc3bebf09bb1e21002823cb293b6096aa1573` |
| Spacing/6 | Number | 6 | `d10fb5c6f2c1657f97e9f040def03039dc8f9f90` |
| Spacing/8 | Number | 8 | `83e76cb8b41b242168d2ece37b518254da3aed76` |
| Spacing/10 | Number | 10 | `0acd59bce5af316f6dad3620b562a79084e9859c` |
| Spacing/12 | Number | 12 | `151c9c2945b80de007c66294ee5a24cff720f31f` |
| Spacing/16 | Number | 16 | `4e6d46fe1c3497cad4f5631dc218510958d26717` |
| Spacing/20 | Number | 20 | `235dd369a7f3ac10a9c64757c0befc332dc181f6` |
| Spacing/24 | Number | 24 | `466cf4d22aa0d611e3f4fa2f9df85c45cf182359` |
| Spacing/32 | Number | 32 | `118bcf89aa45d2495837769d857bd80126ec3ea8` |
| Spacing/40 | Number | 40 | `e4f99406ae0c805417194f0d1e69d6b58dbae138` |
| Spacing/48 | Number | 48 | `5fec6948a98201ae873dcc49c26431d29993c5b4` |
| Spacing/64 | Number | 64 | `cf5dd45c2f8f9e69037d4222d3ec6a488513faf6` |
| Radius/none | Number | 0 | `a74b7e4205c866851702140d6294d302649ed78c` |
| Radius/xs | Number | 2 | `c88f53da414569e4c8dd55787e0940acecfa8c25` |
| Radius/sm | Number | 4 | `419109cb2363061518d9b709134e8569157bce23` |
| Radius/md | Number | 6 | `c084a5f3dfadc6557e560b9937de478c492a878c` |
| Radius/lg | Number | 8 | `abdee0a1ac86674a14f29e2678e37cde8e0f61fa` |
| Radius/xl | Number | 10 | `4e091639847c211b70e82bb70103c7b436d9bb63` |
| Radius/2xl | Number | 12 | `4615090e564c8708cbd81352970c9bdf663c4e79` |
| Radius/full | Number | 9999 | `037a7d61d6d6a48d3b274b8f550e7b60a47e7fc2` |
| Height/SM | Number | 32 | `b0c2ac4cac639132620c99838f9e0f744a4eadf7` |
| Height/MD | Number | 40 | `7f2d5096fb9bc675ad05cb7ffacd1f1197814d1e` |
| Height/LG | Number | 48 | `a589c7fcdbf79f942f66d1334d7a2e20adf84d98` |
| Height/XL | Number | 56 | `33265e0c668ef37f03c26e70e04311fa24d55be8` |

## Reference sections

- [Business · Web](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=172-10612) `172:10612`: Business application flow, web. Also the source of field types for dashboard section editing.
- [Business · Mobile](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=954-3979) `954:3979`: Business application flow, mobile.
- [Business · Portal states · Web](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=1129-13642) `1129:13642`: Post-submit portal states.
- [Business · Portal states · Mobile](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=1135-15164) `1135:15164`
- [Consumer · Designs](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=9-594) `9:594`: Consumer application flow.
- [Auto Loan · Loan Web 1](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=449-10429) `449:10429`: Loan web flow, frames Loan Web 1–5.
- [Auto Loan · Loan Mobile 1](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=449-10374) `449:10374`: Loan mobile flow, frames Loan Mobile 1–5.
- [Portal V2 · Overview](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=36-1342) `36:1342`: Member portal.
- [Portal V2 · Applications](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=36-1343) `36:1343`
- [Portal V2 · Profile](https://www.figma.com/design/PA5pr1Q8KLfbjTxdAbFm0V/Short-app-library?node-id=40-2341) `40:2341`
