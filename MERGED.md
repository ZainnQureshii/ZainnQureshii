# Merged open source pull requests

**Total: 443** (423 merged on GitHub, 20 landed through the project's internal review).

Some projects do not merge on GitHub. Meta imports a pull request into its internal repository,
lands it there and closes the GitHub pull request with a note that names the landed commit. The
GitHub Docs team landed one fix in its own pull request with me as co-author. Each internal landing
below links to the commit that landed.

## Landed through internal review (20)

| Landed | Organization | Pull request | Title | Landed commit |
|---|---|---|---|---|
| 2027-01-02 | AMD | [ROCm/FastFlowLM#1821](https://github.com/ROCm/FastFlowLM/pull/1821) | fix(server): read multipart forms as .NET and Dart clients send them | [36e6058](https://github.com/ROCm/FastFlowLM/commit/36e60581d915ee43194ac070b439cd46fbb6e2c4) |
| 2026-12-30 | Meta | [facebookresearch/faiss#6187](https://github.com/facebookresearch/faiss/pull/6187) | Fix downcast and flip_to_ivf of IndexHNSW2Level | [5cd8527](https://github.com/facebookresearch/faiss/commit/5cd85277c07f41d32c838cc72a25dc9dfc9e5eff) |
| 2026-12-28 | Meta | [meta/hermes#2308](https://github.com/meta/hermes/pull/2308) | Validate toFixed receivers before coercing fractionDigits | [62e0f94](https://github.com/meta/hermes/commit/62e0f94b15116b6141446bfa902b3cf7ca2308db) |
| 2026-12-22 | Meta | [meta/Ax#5338](https://github.com/meta/Ax/pull/5338) | Fix row offset in SobolSensitivity second order bootstrap indices | [c0aefa1](https://github.com/meta/Ax/commit/c0aefa11b92f650e24bb91e9287805dee1cdbbe4) |
| 2026-12-21 | Meta | [meta/idb#1003](https://github.com/meta/idb/pull/1003) | Quote gzip and gunzip paths with shlex.quote | [936546e](https://github.com/meta/idb/commit/936546e4243c8277703c508dfcb74304aa154d2c) |
| 2026-12-16 | Meta | [meta-pytorch/torchrec#5250](https://github.com/meta-pytorch/torchrec/pull/5250) | Honor dtype for MLP's swish_layernorm activation | [e515d68](https://github.com/meta-pytorch/torchrec/commit/e515d68f2fbdac518775aa6aa14197da819e0bf6) |
| 2026-12-10 | Meta | [meta/time#614](https://github.com/meta/time/pull/614) | ntpcheck: fail when signfile cannot read the input | [b8ef719](https://github.com/meta/time/commit/b8ef719a4987a1319247eaaf8bfe859f386b2c4b) |
| 2026-12-09 | Meta | [meta/igl#461](https://github.com/meta/igl/pull/461) | igl \| vulkan \| Fix maximum mip levels for 3D textures in Texture::create() | [2c283b3](https://github.com/meta/igl/commit/2c283b3c2dd6b92f2438132535e23627606a189e) |
| 2026-12-09 | Meta | [facebookincubator/scrut#87](https://github.com/facebookincubator/scrut/pull/87) | Preserve testcase configuration when updating Markdown | [1475174](https://github.com/facebookincubator/scrut/commit/14751749ab37e84fc726087669b40a9bea9ab728) |
| 2026-12-08 | Meta | [meta-pytorch/torchft#412](https://github.com/meta-pytorch/torchft/pull/412) | Clamp retry backoff sleep to the timeout deadline | [e959164](https://github.com/meta-pytorch/torchft/commit/e959164a40e4ef128446895088666aeed54ef9cb) |
| 2026-12-08 | Meta | [meta-pytorch/botorch#3590](https://github.com/meta-pytorch/botorch/pull/3590) | Fix dead Ax and paper links in docs and MOBO tutorials | [4e860b7](https://github.com/meta-pytorch/botorch/commit/4e860b7adf9ec60a4a996b6c045c60b5379872f1) |
| 2026-12-02 | Meta | [meta/memlab#184](https://github.com/meta/memlab/pull/184) | fix(core): honor snapshot inputs in find-leaks | [1d31027](https://github.com/meta/memlab/commit/1d31027535593da161382247af435e6175c7ac0e) |
| 2026-12-01 | Meta | [facebookresearch/pytorch3d#2069](https://github.com/facebookresearch/pytorch3d/pull/2069) | Keep dtype when indexing Translate, Scale and Rotate | [69d6a58](https://github.com/facebookresearch/pytorch3d/commit/69d6a5804ff978799a29bfa37a8bdcf27daaff85) |
| 2026-11-30 | Meta | [meta/openzl#1275](https://github.com/meta/openzl/pull/1275) | Terminate the last SDDL statement at end of file | [c01b720](https://github.com/meta/openzl/commit/c01b72013ab528b0088d55ca0bab84f917c7af4b) |
| 2026-11-30 | Meta | [meta-pytorch/monarch#5428](https://github.com/meta-pytorch/monarch/pull/5428) | Fix broken guide links in Monarch documentation | [2350a51](https://github.com/meta-pytorch/monarch/commit/2350a511840c917e7ece8a24bbea6ea8ad5b67cd) |
| 2026-11-24 | Meta | [meta/watchman#1371](https://github.com/meta/watchman/pull/1371) | Await the log queue in pywatchman_aio pop_log | [6d92cfd](https://github.com/meta/watchman/commit/6d92cfdca7fe1c3efe510d616b121340fe35b94c) |
| 2026-11-19 | Meta | [meta/folly#2742](https://github.com/meta/folly/pull/2742) | Handle signed overflow in checked_div and checked_mod | [e7490bb](https://github.com/meta/folly/commit/e7490bbdf297d3a85161106a59df9fe8811e8eec) |
| 2026-11-16 | Meta | [meta/memlab#177](https://github.com/meta/memlab/pull/177) | fix(e2e): fall back to the built-in synthesizers when plugin discovery finds none | [a9891dd](https://github.com/meta/memlab/commit/a9891dd21fde59ea8cca90ab1b1d71bf09bc363a) |
| 2026-11-12 | Meta | [facebookresearch/faiss#5882](https://github.com/facebookresearch/faiss/pull/5882) | Fix pack_bitstrings with NumPy bit widths | [65a4e38](https://github.com/facebookresearch/faiss/commit/65a4e3880ece1494c9d79e06f886c89810a1f85a) |
| 2026-11-10 | GitHub | [github/docs#46876](https://github.com/github/docs/pull/46876) | Fix variable examples in reusable content docs | [e38b7f3](https://github.com/github/docs/commit/e38b7f35ef5ae31db6d918a44083c75745b03a88) |

## Merged on GitHub (423)

| Merged | Pull request | Title |
|---|---|---|
| 2027-01-02 | [Netflix/atlas#2099](https://github.com/Netflix/atlas/pull/2099) | core: omit unmatched legend capture groups |
| 2027-01-02 | [microsoft/mimalloc#1585](https://github.com/microsoft/mimalloc/pull/1585) | Fix the mimalloc.o build without the static library |
| 2027-01-02 | [microsoft/playwright#45075](https://github.com/microsoft/playwright/pull/45075) | fix(junit): report output of skipped and interrupted tests |
| 2027-01-02 | [google/go-cloud#3958](https://github.com/google/go-cloud/pull/3958) | docstore/memdocstore: keep projected nulls, don't panic on null decode |
| 2027-01-02 | [airbnb/lottie-ios#2745](https://github.com/airbnb/lottie-ios/pull/2745) | Don't fail decoding when text tracking (`tr`) is missing |
| 2027-01-02 | [NVIDIA/SkillEvaluator#1359](https://github.com/NVIDIA/SkillEvaluator/pull/1359) | fix(reporting): count zero skills in GitHub summaries when no checks run |
| 2027-01-02 | [dotnet/roslynator#2006](https://github.com/dotnet/roslynator/pull/2006) | Fix RR0035 to unwrap nullable value types and add parentheses |
| 2027-01-02 | [DotNetLiguria/dotnetliguriawebsite#83](https://github.com/DotNetLiguria/dotnetliguriawebsite/pull/83) | Hide the generated file name in the event materials |
| 2027-01-02 | [dotnet/iot#2678](https://github.com/dotnet/iot/pull/2678) | Fix negative acceleration readings in Adxl357 |
| 2027-01-02 | [microsoft/ai-agents-for-beginners#831](https://github.com/microsoft/ai-agents-for-beginners/pull/831) | [Lesson-14] Fix workflow and middleware examples for Agent Framework 1.26 |
| 2027-01-02 | [microsoft/tgrep#256](https://github.com/microsoft/tgrep/pull/256) | Exclude every line of a multiline match with -U -v |
| 2027-01-02 | [PowerShell/DSC#1973](https://github.com/PowerShell/DSC/pull/1973) | Fix `/31` range and number checks in the CIDR functions |
| 2027-01-02 | [microsoft/playwright#45152](https://github.com/microsoft/playwright/pull/45152) | fix(routing): match origins in a glob brace group |
| 2027-01-01 | [microsoft/vcpkg#56092](https://github.com/microsoft/vcpkg/pull/56092) | [unixodbc] Fix CMake usage text |
| 2027-01-01 | [google/agentmesh#1179](https://github.com/google/agentmesh/pull/1179) | fix(llmgateway): report a prompt Gemini blocked as filtered |
| 2027-01-01 | [google/go-cloud#3956](https://github.com/google/go-cloud/pull/3956) | docstore/driver: encode values whose marshaler methods have pointer receivers |
| 2027-01-01 | [dotnet/roslynator#1992](https://github.com/dotnet/roslynator/pull/1992) | Fix RCS1146 for overloaded and dynamic null comparisons |
| 2027-01-01 | [dotnet/fsharp#21260](https://github.com/dotnet/fsharp/pull/21260) | Fix two dead links in the contributor guides |
| 2027-01-01 | [apple/swift-protobuf#2433](https://github.com/apple/swift-protobuf/pull/2433) | Accept map entries without a key or value in TextFormat |
| 2027-01-01 | [Tencent/tdesign-react#4586](https://github.com/Tencent/tdesign-react/pull/4586) | fix(Menu): respect 0 and an empty string as the controlled value |
| 2027-01-01 | [NVIDIA/SkillEvaluator#1237](https://github.com/NVIDIA/SkillEvaluator/pull/1237) | fix(tier1): handle continued pins in the requirements hygiene check |
| 2027-01-01 | [GoogleCloudPlatform/scion#8152](https://github.com/GoogleCloudPlatform/scion/pull/8152) | fix(cmd): keep relative paths local in harness-config install |
| 2026-12-31 | [NVIDIA/NemoClaw#15573](https://github.com/NVIDIA/NemoClaw/pull/15573) | fix(install): name the failed download when macOS curl exits 0 |
| 2026-12-31 | [Azure/bicep#20797](https://github.com/Azure/bicep/pull/20797) | Preserve numeric copy counts and inputs when decompiling |
| 2026-12-31 | [Azure/bicep#20795](https://github.com/Azure/bicep/pull/20795) | Keep the condition on looped modules when decompiling |
| 2026-12-31 | [google/sentencepiece#1427](https://github.com/google/sentencepiece/pull/1427) | fix: honor the model whitespace suffix in spm_normalize |
| 2026-12-31 | [google/syzkaller#8370](https://github.com/google/syzkaller/pull/8370) | tools/syz-db: delete programs that become empty in rm |
| 2026-12-31 | [NVIDIA-NeMo/Automodel#5553](https://github.com/NVIDIA-NeMo/Automodel/pull/5553) | fix(datasets): keep non-ASCII tool arguments readable in ChatDataset |
| 2026-12-31 | [github/awesome-copilot#7605](https://github.com/github/awesome-copilot/pull/7605) | Preserve dot paths in CodeTour skeletons 🤖🤖🤖 |
| 2026-12-31 | [awslabs/cli-agent-orchestrator#2156](https://github.com/awslabs/cli-agent-orchestrator/pull/2156) | fix(skills): refuse to remove a skill with a mount or a protected entry in it |
| 2026-12-31 | [google/sentencepiece#1430](https://github.com/google/sentencepiece/pull/1430) | fix(python): accept any iterable of sentences in Train |
| 2026-12-31 | [microsoft/conductor#779](https://github.com/microsoft/conductor/pull/779) | fix(engine): identify group outputs by name, not by their keys |
| 2026-12-30 | [github/gitignore#4964](https://github.com/github/gitignore/pull/4964) | Keep Android manifest inputs visible in the Unreal Engine template |
| 2026-12-30 | [angular/angular#72798](https://github.com/angular/angular/pull/72798) | fix(common): use AM/PM when a locale has no extra day periods |
| 2026-12-30 | [microsoft/conductor#776](https://github.com/microsoft/conductor/pull/776) | fix(engine): pass native bool and null through input_mapping |
| 2026-12-30 | [dotnet/roslynator#1990](https://github.com/dotnet/roslynator/pull/1990) | Fix RR0034 to preserve the right operand grouping |
| 2026-12-30 | [microsoft/waza#1740](https://github.com/microsoft/waza/pull/1740) | fix(cli): fall back to an existing path for bare tokens profile/suggest arguments |
| 2026-12-30 | [google/syzkaller#8366](https://github.com/google/syzkaller/pull/8366) | pkg/email: keep no-newline markers and git extended headers in ParsePatch |
| 2026-12-30 | [PaloAltoNetworks/docusaurus-openapi-docs#1811](https://github.com/PaloAltoNetworks/docusaurus-openapi-docs/pull/1811) | fix(plugin): omit the empty Schemas category when every schema has x-tags |
| 2026-12-30 | [NVIDIA-NeMo/labs-molt#369](https://github.com/NVIDIA-NeMo/labs-molt/pull/369) | fix(grader): accept ft and in as unit suffixes |
| 2026-12-30 | [google/libphonenumber#4133](https://github.com/google/libphonenumber/pull/4133) | Correct the AsYouTypeFormatter docs on full-width and Arabic-Indic digits |
| 2026-12-30 | [google/bumble#1077](https://github.com/google/bumble/pull/1077) | rfcomm: close the DLC when the peer disconnects it |
| 2026-12-30 | [dotnet/iot#2676](https://github.com/dotnet/iot/pull/2676) | Fix negative temperature readings in Mcp960x |
| 2026-12-30 | [dotnet/iot#2674](https://github.com/dotnet/iot/pull/2674) | Fix negative temperature readings in Max31856 |
| 2026-12-30 | [NVIDIA/AutoFA#91](https://github.com/NVIDIA/AutoFA/pull/91) | fix(data): interpolate medians in efficiency metrics |
| 2026-12-30 | [google/wuffs#319](https://github.com/google/wuffs/pull/319) | example/mzcat, example/zcat: decode concatenated gzip and bzip2 streams |
| 2026-12-30 | [dotnet/iot#2672](https://github.com/dotnet/iot/pull/2672) | Fix negative temperature readings in Seesaw |
| 2026-12-30 | [react/yoga#2244](https://github.com/react/yoga/pull/2244) | Keep a node's config alive in the JavaScript bindings |
| 2026-12-30 | [chinabugotech/hutool#4487](https://github.com/chinabugotech/hutool/pull/4487) | fix: Convert 转换嵌套泛型字段时正确创建 EnumMap、SortedMap 等类型 |
| 2026-12-30 | [Tencent/tmagic-editor#726](https://github.com/Tencent/tmagic-editor/pull/726) | fix(editor): keep the order of several layers dragged down together |
| 2026-12-30 | [Tencent/tmagic-editor#728](https://github.com/Tencent/tmagic-editor/pull/728) | fix(editor): collect data source bindings that follow another changed object |
| 2026-12-30 | [google/mantis#217](https://github.com/google/mantis/pull/217) | fix(knowledge): keep still present findings out of --outcome fixed |
| 2026-12-29 | [airbnb/lottie-ios#2736](https://github.com/airbnb/lottie-ios/pull/2736) | Preserve text tracking in the Main Thread rendering engine |
| 2026-12-29 | [NVIDIA/skills#1155](https://github.com/NVIDIA/skills/pull/1155) | docs: link Manual Fallback to the skills catalog |
| 2026-12-29 | [NVIDIA/NVFlare#6144](https://github.com/NVIDIA/NVFlare/pull/6144) | Let the model quantizer pass 0-d parameters it cannot encode |
| 2026-12-29 | [microsoft/conductor#771](https://github.com/microsoft/conductor/pull/771) | fix(providers): count completed calls in partial run usage |
| 2026-12-29 | [apple/swift-protobuf#2425](https://github.com/apple/swift-protobuf/pull/2425) | Decode `\u` escapes in JSON `bytes` fields |
| 2026-12-29 | [apple/swift-protobuf#2423](https://github.com/apple/swift-protobuf/pull/2423) | Accept the uppercase `0X` hex prefix in TextFormat |
| 2026-12-29 | [mautic/mautic#18525](https://github.com/mautic/mautic/pull/18525) | Accept Primary company mapping when Company Name is required |
| 2026-12-29 | [microsoft/playwright#45102](https://github.com/microsoft/playwright/pull/45102) | fix(mcp): match the default port in wildcard port origins |
| 2026-12-29 | [microsoft/vcpkg#56014](https://github.com/microsoft/vcpkg/pull/56014) | [vowpal-wabbit] Fix find_package(VowpalWabbit) |
| 2026-12-29 | [microsoft/vcpkg#56036](https://github.com/microsoft/vcpkg/pull/56036) | [cocoyaxi] Fix find_package(coost) |
| 2026-12-29 | [dotnet/iot#2668](https://github.com/dotnet/iot/pull/2668) | Fix ambient pressure calibration in Scd4x |
| 2026-12-29 | [google/adk-go#3256](https://github.com/google/adk-go/pull/3256) | fix(adka2a): don't fail the task on a large integer in a tool result |
| 2026-12-29 | [firebase/firebase-ios-sdk#17307](https://github.com/firebase/firebase-ios-sdk/pull/17307) | fix(ai): encode `JSONValue` numbers without changing their value |
| 2026-12-29 | [NVIDIA/SkillEvaluator#1201](https://github.com/NVIDIA/SkillEvaluator/pull/1201) | fix(tier1): treat a bare URL in requirements.txt as a direct reference |
| 2026-12-29 | [google/go-github#4921](https://github.com/google/go-github/pull/4921) | fix: Allow partial network configuration updates |
| 2026-12-29 | [dotnet/iot#2670](https://github.com/dotnet/iot/pull/2670) | Fix negative temperature readings in Ds3231 |
| 2026-12-29 | [dotnet/iot#2666](https://github.com/dotnet/iot/pull/2666) | Fix negative shunt voltage readings in Ina236 |
| 2026-12-29 | [golang/geo#347](https://github.com/golang/geo/pull/347) | s2: add full polygons to their index |
| 2026-12-29 | [NVIDIA/SkillEvaluator#1189](https://github.com/NVIDIA/SkillEvaluator/pull/1189) | fix(tier2): compare Python scripts that start with a UTF-8 byte order mark |
| 2026-12-29 | [react/yoga#2242](https://github.com/react/yoga/pull/2242) | Only reset owned children in YGNodeSetChildren |
| 2026-12-29 | [google/highway#3639](https://github.com/google/highway/pull/3639) | Fix the Zen4 static-dispatch flags in the README |
| 2026-12-29 | [Tencent/puerts#2394](https://github.com/Tencent/puerts/pull/2394) | fix(unity): make console.warn work outside Unity |
| 2026-12-29 | [boa-dev/boa#5714](https://github.com/boa-dev/boa/pull/5714) | Fix the common.rs link in the fuzz README |
| 2026-12-28 | [google/keep-sorted#164](https://github.com/google/keep-sorted/pull/164) | fix: Stop adding blank lines with group_end_regex and newline_separated. |
| 2026-12-28 | [microsoft/FluidFramework#29016](https://github.com/microsoft/FluidFramework/pull/29016) | fix(fetch-tool): make the fluid-fetch and replayTool commands start |
| 2026-12-28 | [google/model-viewer#5246](https://github.com/google/model-viewer/pull/5246) | docs: let npm resolve the Three.js peer dependency |
| 2026-12-28 | [microsoft/conductor#766](https://github.com/microsoft/conductor/pull/766) | fix(engine): treat null as false in route conditions |
| 2026-12-28 | [microsoft/FLAML#1766](https://github.com/microsoft/FLAML/pull/1766) | fix(tune): accept nested points_to_evaluate in OptunaSearch |
| 2026-12-28 | [angular/angularfire#3871](https://github.com/angular/angularfire/pull/3871) | docs(compat): fix the Firestore and Realtime Database guide examples |
| 2026-12-28 | [Azure/bicep#20780](https://github.com/Azure/bicep/pull/20780) | Keep format() calls which can't be interpolated when decompiling |
| 2026-12-28 | [microsoft/garnet#2552](https://github.com/microsoft/garnet/pull/2552) | [Config] Convert cluster-node-timeout to seconds when importing redis.conf |
| 2026-12-28 | [spring-projects/spring-amqp#4001](https://github.com/spring-projects/spring-amqp/pull/4001) | Fix headers exchange name in Logback AmqpAppender |
| 2026-12-28 | [Netflix/atlas#2082](https://github.com/Netflix/atlas/pull/2082) | document the JDK 17 build prerequisite |
| 2026-12-28 | [github/explore#5507](https://github.com/github/explore/pull/5507) | Fix the repository link on the Transformers topic |
| 2026-12-28 | [github/explore#5506](https://github.com/github/explore/pull/5506) | Fix the repository link on the Firefox topic |
| 2026-12-28 | [dotnet/MQTTnet#2308](https://github.com/dotnet/MQTTnet/pull/2308) | Fix TestApp README link and port 0 connections |
| 2026-12-28 | [Tencent/cherry-markdown#2076](https://github.com/Tencent/cherry-markdown/pull/2076) | fix(previewer): toggle the clicked checkbox when the document has `[X]`, `*`, `+` or quoted tasks |
| 2026-12-28 | [aws/cdk-blocks#2078](https://github.com/aws/cdk-blocks/pull/2078) | fix(bb-knowledge-base): read Bedrock's simplified metadata format in the local mock |
| 2026-12-28 | [Tencent/AngelSlim#446](https://github.com/Tencent/AngelSlim/pull/446) | fix(speculative): resume data generation by saved sample id |
| 2026-12-28 | [Tencent/WePocketModel#40](https://github.com/Tencent/WePocketModel/pull/40) | fix(photo-finder): index duplicate photos once and keep them on re-index |
| 2026-12-28 | [awslabs/cli-agent-orchestrator#2087](https://github.com/awslabs/cli-agent-orchestrator/pull/2087) | fix(skills): let --force replace a skill in a mounted or linked store |
| 2026-12-28 | [Tencent/cherry-markdown#2078](https://github.com/Tencent/cherry-markdown/pull/2078) | fix(emoji): render emoji names that contain a hyphen |
| 2026-12-28 | [Tencent/puerts#2392](https://github.com/Tencent/puerts/pull/2392) | fix: run timers with the same delay in the order they were added |
| 2026-12-27 | [GoogleCloudPlatform/knowledge-compiler#50](https://github.com/GoogleCloudPlatform/knowledge-compiler/pull/50) | fix(sync): pull shared patterns stored in subfolders |
| 2026-12-27 | [github/choosealicense.com#1430](https://github.com/github/choosealicense.com/pull/1430) | Say how to replace [projecturl] in the NCSA license |
| 2026-12-27 | [dotnet/BenchmarkDotNet#3390](https://github.com/dotnet/BenchmarkDotNet/pull/3390) | Use the current config API in the C# and VB templates and docs |
| 2026-12-27 | [github/choosealicense.com#1427](https://github.com/github/choosealicense.com/pull/1427) | Fix script/check-approval and rake approved_licenses |
| 2026-12-27 | [microsoft/playwright#45034](https://github.com/microsoft/playwright/pull/45034) | fix(codegen): use DblclickOptions for Java double clicks |
| 2026-12-27 | [sequelize/sequelize#18610](https://github.com/sequelize/sequelize/pull/18610) | docs(core): correct transaction enum examples |
| 2026-12-27 | [meta/hyperion#315](https://github.com/meta/hyperion/pull/315) | Keep event index zero when restoring the session counter |
| 2026-12-27 | [NVIDIA-NeMo/Automodel#5508](https://github.com/NVIDIA-NeMo/Automodel/pull/5508) | fix(datasets): keep a space between HellaSwag contexts and endings |
| 2026-12-27 | [google/vrooom#63](https://github.com/google/vrooom/pull/63) | fix(spirv): evaluate vector arithmetic in specialization constants |
| 2026-12-27 | [NVIDIA/stdexec#2679](https://github.com/NVIDIA/stdexec/pull/2679) | Fix libdispatch bulk for negative shapes |
| 2026-12-27 | [NVIDIA-NeMo/labs-molt#352](https://github.com/NVIDIA-NeMo/labs-molt/pull/352) | fix(sft): train nothing when max_len cuts off the last turn's reply |
| 2026-12-27 | [awslabs/cli-agent-orchestrator#2065](https://github.com/awslabs/cli-agent-orchestrator/pull/2065) | fix(skills): keep the installed skill until its replacement is copied |
| 2026-12-27 | [google/go-github#4898](https://github.com/google/go-github/pull/4898) | fix: Filter advisories by all given CWEs |
| 2026-12-26 | [xbmc/xbmc#30374](https://github.com/xbmc/xbmc/pull/30374) | [docs] Fix source path and links in cmake/README.md |
| 2026-12-26 | [google/budoux#1630](https://github.com/google/budoux/pull/1630) | fix(python): keep the last slash of a form URL when the style is added |
| 2026-12-26 | [namhyung/uftrace#2088](https://github.com/namhyung/uftrace/pull/2088) | mcount: Do not split UTF-8 characters in long strings |
| 2026-12-26 | [microsoft/FLAML#1749](https://github.com/microsoft/FLAML/pull/1749) | fix: keep the full learner name in get_output_from_log |
| 2026-12-26 | [dotnet/roslynator#1887](https://github.com/dotnet/roslynator/pull/1887) | Link the CLI SDK requirements before the install command in README |
| 2026-12-26 | [mattermost/mattermost#38746](https://github.com/mattermost/mattermost/pull/38746) | Use mmctl in bot account conversion instructions |
| 2026-12-26 | [mingrammer/diagrams#1281](https://github.com/mingrammer/diagrams/pull/1281) | docs: explain how custom icon paths resolve with a subdirectory filename |
| 2026-12-25 | [GoogleCloudPlatform/scion#7900](https://github.com/GoogleCloudPlatform/scion/pull/7900) | fix(hub): check digest-pinned images by their digest |
| 2026-12-25 | [dotnet/iot#2663](https://github.com/dotnet/iot/pull/2663) | Fix negative temperatures in Am2320 |
| 2026-12-25 | [chinabugotech/hutool#4409](https://github.com/chinabugotech/hutool/pull/4409) | fix: resolve nested generic types in JSON bean fields |
| 2026-12-25 | [microsoft/ResearchStudio#71](https://github.com/microsoft/ResearchStudio/pull/71) | docs(idea-spark): fix two dead links in the runbook and the schema notes |
| 2026-12-24 | [NVlabs/Sana#635](https://github.com/NVlabs/Sana/pull/635) | docs: fix Diffusers links in the 8-bit Sana guide |
| 2026-12-24 | [PathOfBuildingCommunity/PathOfBuilding#10664](https://github.com/PathOfBuildingCommunity/PathOfBuilding/pull/10664) | Fix error when the Calcs tab search contains ( or [ |
| 2026-12-24 | [microsoft/vscode-cpptools#14942](https://github.com/microsoft/vscode-cpptools/pull/14942) | Fix contributor links and setup steps in the extension docs |
| 2026-12-24 | [namhyung/uftrace#2081](https://github.com/namhyung/uftrace/pull/2081) | replay: Always print "u" format arguments in decimal |
| 2026-12-23 | [microsoft/typespec#12898](https://github.com/microsoft/typespec/pull/12898) | Fix the README OpenAPI output path and version |
| 2026-12-23 | [microsoft/edit#1032](https://github.com/microsoft/edit/pull/1032) | Rebuild when the ICU export settings change |
| 2026-12-23 | [microsoft/edit#1035](https://github.com/microsoft/edit/pull/1035) | Fix the macOS default for EDIT_CFG_ICU_CPP_EXPORTS in the README |
| 2026-12-23 | [google/libphonenumber#4132](https://github.com/google/libphonenumber/pull/4132) | Correct the as-you-type output in the README example |
| 2026-12-22 | [microsoft/tgrep#243](https://github.com/microsoft/tgrep/pull/243) | Document the Rust 1.88 minimum for checkout installs and builds |
| 2026-12-22 | [Tencent/libpag#3889](https://github.com/Tencent/libpag/pull/3889) | Update the stale Metal screenshot test notes in the test rules |
| 2026-12-22 | [Azure/Azure-Sentinel#16026](https://github.com/Azure/Azure-Sentinel/pull/16026) | Fix the deploy buttons and images in the Jira Audit playbook guides |
| 2026-12-22 | [Azure/Azure-Sentinel#16025](https://github.com/Azure/Azure-Sentinel/pull/16025) | Fix the deploy buttons in the Azure AD group watchlist playbook README |
| 2026-12-22 | [espeak-ng/espeak-ng#2740](https://github.com/espeak-ng/espeak-ng/pull/2740) | fix(setlengths): return OK from SetParameter for punctuation and capitals |
| 2026-12-22 | [microsoft/mimalloc#1554](https://github.com/microsoft/mimalloc/pull/1554) | Fix the version in the CMake find_package example |
| 2026-12-22 | [firebase/firebase-ios-sdk#17290](https://github.com/firebase/firebase-ios-sdk/pull/17290) | [Docs] Fix the open issues link in SwiftPackageManager.md |
| 2026-12-21 | [google/adk-go#3026](https://github.com/google/adk-go/pull/3026) | docs(workflow): clarify which samples require a Gemini API key |
| 2026-12-21 | [Azure/azure-cli#34604](https://github.com/Azure/azure-cli/pull/34604) | {Docs} Fix #14655: Correct the Python requirement for contributor setup |
| 2026-12-21 | [microsoft/inshellisense#529](https://github.com/microsoft/inshellisense/pull/529) | docs: add the zsh plugin path for users who set ZDOTDIR |
| 2026-12-21 | [Azure/bicep#20756](https://github.com/Azure/bicep/pull/20756) | Fix the icon directory links in the README License section |
| 2026-12-21 | [google/comprehensive-rust#3320](https://github.com/google/comprehensive-rust/pull/3320) | Use `cargo xtask` commands in the unsafe deep dive setup page |
| 2026-12-21 | [cvat-ai/cvat#11512](https://github.com/cvat-ai/cvat/pull/11512) | Fix profile creation when no default is set |
| 2026-12-21 | [google/adk-go#3030](https://github.com/google/adk-go/pull/3030) | docs(examples): explain Responses console streaming defaults |
| 2026-12-21 | [google/syzkaller#8332](https://github.com/google/syzkaller/pull/8332) | docs: fix example configs rejected by the config parser |
| 2026-12-21 | [awslabs/llrt#2025](https://github.com/awslabs/llrt/pull/2025) | docs: fix the SAM container example build and test steps |
| 2026-12-21 | [apple/container#2486](https://github.com/apple/container/pull/2486) | Correct builder emulation documentation when Rosetta is disabled |
| 2026-12-21 | [apple/swift-protobuf#2394](https://github.com/apple/swift-protobuf/pull/2394) | Fix the --swift_out flag in the plugin options example |
| 2026-12-21 | [NVIDIA/warp#2635](https://github.com/NVIDIA/warp/pull/2635) | Quote the examples extra in pip commands [GH-2634] |
| 2026-12-21 | [Tencent/puerts#2389](https://github.com/Tencent/puerts/pull/2389) | docs(unity): fix WebGL package links and local install steps |
| 2026-12-21 | [Tencent/puerts#2388](https://github.com/Tencent/puerts/pull/2388) | docs: fix dead changelog and known issues links in README |
| 2026-12-20 | [apple/containerization#1067](https://github.com/apple/containerization/pull/1067) | Fix the Swift 6 examples in the CloudHypervisor README |
| 2026-12-20 | [awslabs/llrt#2024](https://github.com/awslabs/llrt/pull/2024) | docs: fix the local SAM container example URL |
| 2026-12-20 | [google/go-github#4813](https://github.com/google/go-github/pull/4813) | docs: Use the built-in organization iterator |
| 2026-12-20 | [meta/opaque-ke#443](https://github.com/meta/opaque-ke/pull/443) | Document Rand's sys_rng feature for API examples |
| 2026-12-20 | [premake/premake-core#2838](https://github.com/premake/premake-core/pull/2838) | Use IncludePath for external include dirs with MSVC toolsets before v142 |
| 2026-12-19 | [istio/istio#63202](https://github.com/istio/istio/pull/63202) | dns: answer search-suffixed wildcard lookups with addresses |
| 2026-12-19 | [github/markup#2131](https://github.com/github/markup/pull/2131) | Fix the broken Primer link in the contributing guide |
| 2026-12-19 | [PointCloudLibrary/pcl#6538](https://github.com/PointCloudLibrary/pcl/pull/6538) | [io] Preserve sensor pose precision in PCD and PLY writers |
| 2026-12-19 | [microsoft/TypeChat#574](https://github.com/microsoft/TypeChat/pull/574) | docs(python): fix the install and run commands for the examples |
| 2026-12-18 | [apple/containerization#1066](https://github.com/apple/containerization/pull/1066) | Correct the SwiftPM minor-version requirement in the README |
| 2026-12-18 | [dotnet/orleans#11769](https://github.com/dotnet/orleans/pull/11769) | docs(durable-jobs): repair links after package consolidation |
| 2026-12-18 | [microsoft/ML-For-Beginners#1125](https://github.com/microsoft/ML-For-Beginners/pull/1125) | [NLP] Fix the data path in the first Hotel Reviews example |
| 2026-12-18 | [labstack/echo#3181](https://github.com/labstack/echo/pull/3181) | docs(middleware): correct CORS AllowMethods and AllowHeaders defaults |
| 2026-12-18 | [microsoft/generative-ai-for-beginners#1553](https://github.com/microsoft/generative-ai-for-beginners/pull/1553) | Add the missing Jupyter install step to the local setup guides |
| 2026-12-18 | [microsoft/ai-agents-for-beginners#820](https://github.com/microsoft/ai-agents-for-beginners/pull/820) | [Lesson-08] Fix the Python workflow examples for Agent Framework 1.26 |
| 2026-12-18 | [microsoft/vscode#337820](https://github.com/microsoft/vscode/pull/337820) | Fix setting names in the npm extension README |
| 2026-12-18 | [dotnet/csharplang#10463](https://github.com/dotnet/csharplang/pull/10463) | Extensions speclet: fix code examples |
| 2026-12-18 | [facebookresearch/OpenApps#133](https://github.com/facebookresearch/OpenApps/pull/133) | [Fix] Show Calendar recurrences from their start date |
| 2026-12-17 | [yiisoft/yii2#21157](https://github.com/yiisoft/yii2/pull/21157) | Fix #9842: Render errors for individual array elements in `yii\widgets\ActiveField` |
| 2026-12-17 | [aws-samples/aws-cdk-examples#1341](https://github.com/aws-samples/aws-cdk-examples/pull/1341) | docs: fix broken links and a missing image in four example READMEs |
| 2026-12-17 | [google/fonts#11758](https://github.com/google/fonts/pull/11758) | catalog/designers: link TypeTogether bio to the named projects |
| 2026-12-17 | [google/or-tools#5811](https://github.com/google/or-tools/pull/5811) | cmake: Fix option defaults and conditions in README.md |
| 2026-12-17 | [NVIDIA/SkillSpector#1419](https://github.com/NVIDIA/SkillSpector/pull/1419) | docs: fix the default model import in the LLM analyzer guide |
| 2026-12-17 | [apple/foundationdb#14628](https://github.com/apple/foundationdb/pull/14628) | packaging: ship foundationdb-client.pc in the macOS installer |
| 2026-12-16 | [SFTtech/openage#1843](https://github.com/SFTtech/openage/pull/1843) | convert: propagate parallel media export errors |
| 2026-12-16 | [microsoft/garnet#2502](https://github.com/microsoft/garnet/pull/2502) | [Docs] Fix the checkout paths on the Onboarding page |
| 2026-12-16 | [truffleruby/truffleruby#4659](https://github.com/truffleruby/truffleruby/pull/4659) | Fix the latest dev build download in the CI testing guide |
| 2026-12-16 | [microsoft/garnet#2504](https://github.com/microsoft/garnet/pull/2504) | [Docs] Fix file paths and type names in the developer configuration guide |
| 2026-12-16 | [airbnb/lottie-ios#2717](https://github.com/airbnb/lottie-ios/pull/2717) | Correct default values and error behavior in DotLottieFile loader docs |
| 2026-12-16 | [airbnb/lottie-ios#2718](https://github.com/airbnb/lottie-ios/pull/2718) | Fix code samples in value provider and Interpolatable docs |
| 2026-12-16 | [firebase/functions-samples#1385](https://github.com/firebase/functions-samples/pull/1385) | docs: fix contributor guide and license links in READMEs |
| 2026-12-16 | [dotnet/yarp#3094](https://github.com/dotnet/yarp/pull/3094) | Fix dead link and outdated proxy API names in sample READMEs |
| 2026-12-16 | [google/fonts#11726](https://github.com/google/fonts/pull/11726) | catalog/designers: fix Saber Rastikerdar avatar and ParaType bio links |
| 2026-12-16 | [ianstormtaylor/slate#6407](https://github.com/ianstormtaylor/slate/pull/6407) | Keep custom properties in Range.transform and Point.transform |
| 2026-12-16 | [google/wireit#1579](https://github.com/google/wireit/pull/1579) | Update npm watch commands in the docs |
| 2026-12-16 | [google/wireit#1578](https://github.com/google/wireit/pull/1578) | Fix the documented service type and two schema help links |
| 2026-12-16 | [Canner/WrenAI#2937](https://github.com/Canner/WrenAI/pull/2937) | docs(sdk): list the OpenAI package for the LangChain examples |
| 2026-12-16 | [microsoft/vcpkg#55766](https://github.com/microsoft/vcpkg/pull/55766) | [rapidhash] Fix license |
| 2026-12-15 | [microsoft/WSL#42528](https://github.com/microsoft/WSL/pull/42528) | docs: fix stale source paths in the technical docs |
| 2026-12-15 | [microsoft/playwright-mcp#1906](https://github.com/microsoft/playwright-mcp/pull/1906) | docs: fix persistent profile paths in README |
| 2026-12-15 | [jcubic/jquery.terminal#1090](https://github.com/jcubic/jquery.terminal/pull/1090) | fix local JavaScript and CSS paths in README installation instructions |
| 2026-12-15 | [google/sentencepiece#1407](https://github.com/google/sentencepiece/pull/1407) | python: Use the Japanese model in offset mapping examples |
| 2026-12-15 | [catchorg/Catch2#3253](https://github.com/catchorg/Catch2/pull/3253) | Keep a parent project's USE_FOLDERS setting |
| 2026-12-15 | [holistics/dbml#1091](https://github.com/holistics/dbml/pull/1091) | docs: parseDbmlProject throws CompilerDiagnostics, not CompilerError |
| 2026-12-15 | [aunetx/blur-my-shell#1347](https://github.com/aunetx/blur-my-shell/pull/1347) | Point GNOME 42 and 3.36/3.38 to the right releases in the README |
| 2026-12-15 | [johnfanv2/LenovoLegionLinux#684](https://github.com/johnfanv2/LenovoLegionLinux/pull/684) | docs: use the driver's platform profile names in the power mode guides |
| 2026-12-14 | [github/awesome-copilot#7171](https://github.com/github/awesome-copilot/pull/7171) | Treat standalone Python scripts as entry points in docs-sync-audit 🤖🤖🤖 |
| 2026-12-14 | [skylot/jadx#3111](https://github.com/skylot/jadx/pull/3111) | fix(kotlin-metadata): skip getter rename when the name is already taken |
| 2026-12-14 | [github/spec-kit#5847](https://github.com/github/spec-kit/pull/5847) | fix(extensions): link the git extension README by URL in the github extension README |
| 2026-12-14 | [IronLanguages/ironpython3#2236](https://github.com/IronLanguages/ironpython3/pull/2236) | Fix README shortcut to the Installation section |
| 2026-12-14 | [immichFrame/ImmichFrame#758](https://github.com/immichFrame/ImmichFrame/pull/758) | Fix: Use HTTP for the SPA proxy URL to the Vite dev server |
| 2026-12-14 | [NeogitOrg/neogit#2046](https://github.com/NeogitOrg/neogit/pull/2046) | fix(status): align filenames after Unicode mode labels |
| 2026-12-13 | [danielmiessler/Fabric#2362](https://github.com/danielmiessler/Fabric/pull/2362) | fix(cli): save patterned YouTube playlist output to the requested file |
| 2026-12-13 | [tlaplus/tlaplus#1548](https://github.com/tlaplus/tlaplus/pull/1548) | Add the https:// scheme to the VS Code extension link in USE.md |
| 2026-12-13 | [nlohmann/json#6173](https://github.com/nlohmann/json/pull/6173) | Append JSON_DIAGNOSTICS to a pre-installed target instead of replacing its definitions |
| 2026-12-13 | [tisfeng/Easydict#1417](https://github.com/tisfeng/Easydict/pull/1417) | docs(build): document Xcode 27 requirements |
| 2026-12-13 | [isomorphic-git/isomorphic-git#2530](https://github.com/isomorphic-git/isomorphic-git/pull/2530) | fix: use the remote ref to classify push updates |
| 2026-12-13 | [zeromicro/go-zero#5917](https://github.com/zeromicro/go-zero/pull/5917) | fix(goctl): allow multiple hyphens in API prefixes |
| 2026-12-11 | [valkey-io/valkey#5011](https://github.com/valkey-io/valkey/pull/5011) | Fix valkey-benchmark crash with --precision 0 |
| 2026-12-11 | [valkey-io/valkey#5010](https://github.com/valkey-io/valkey/pull/5010) | Fix valkey-benchmark --precision help text |
| 2026-12-11 | [facebookresearch/context-language-models#19](https://github.com/facebookresearch/context-language-models/pull/19) | Fix false context edits after CRLF tool output |
| 2026-12-10 | [facebookresearch/audioseal#112](https://github.com/facebookresearch/audioseal/pull/112) | Point the VoxPopuli manifest command at the segmented audio |
| 2026-12-09 | [GoogleChrome/lighthouse-ci#1219](https://github.com/GoogleChrome/lighthouse-ci/pull/1219) | fix(cli): honor collect options in autorun healthcheck |
| 2026-12-09 | [go-git/go-git#2572](https://github.com/go-git/go-git/pull/2572) | config: Treat +:&lt;dst> refspecs as deletes |
| 2026-12-09 | [fluent/fluentd#5749](https://github.com/fluent/fluentd/pull/5749) | event_router: keep input emit_records when a filter emits an error, and stop counting Fluentd's log events as input records |
| 2026-12-08 | [CarbonPHP/carbon#170](https://github.com/CarbonPHP/carbon/pull/170) | #168 Preserve microsecond precision in CarbonInterval |
| 2026-12-08 | [openatx/uiautomator2#1240](https://github.com/openatx/uiautomator2/pull/1240) | fix: accept `horizontal` in UiObject.fling and UiObject.scroll |
| 2026-12-07 | [facebookresearch/seamless_communication#586](https://github.com/facebookresearch/seamless_communication/pull/586) | Fix reference and hypothesis order in ASR error rate |
| 2026-12-07 | [meta/jscodeshift#763](https://github.com/meta/jscodeshift/pull/763) | Honor --fail-on-error when --silent is enabled |
| 2026-12-07 | [composer/composer#13309](https://github.com/composer/composer/pull/13309) | Fix archive export-ignore rules with multiple attributes |
| 2026-12-07 | [RT-Thread/rt-thread#12096](https://github.com/RT-Thread/rt-thread/pull/12096) | [tools][scons] Fix global macro list parsing and help |
| 2026-12-07 | [Significant-Gravitas/AutoGPT#16686](https://github.com/Significant-Gravitas/AutoGPT/pull/16686) | docs(platform): remove stray parenthesis from bearer token examples |
| 2026-12-07 | [reactjs/react.dev#8771](https://github.com/reactjs/react.dev/pull/8771) | Document `referrerPolicy` for `<script>` |
| 2026-12-05 | [meta/prophet#2783](https://github.com/meta/prophet/pull/2783) | fix: plot coverage as numeric in R plot_cross_validation_metric |
| 2026-12-04 | [coder/code-server#8181](https://github.com/coder/code-server/pull/8181) | docs: remove broken CI README link from contributing guide |
| 2026-12-03 | [cabaletta/baritone#5186](https://github.com/cabaletta/baritone/pull/5186) | Stop #reset from adding an argument error after its confirmation prompt |
| 2026-12-03 | [goreleaser/goreleaser#7364](https://github.com/goreleaser/goreleaser/pull/7364) | docs: run custom publisher example from the working directory |
| 2026-12-02 | [corsairdev/corsair#2834](https://github.com/corsairdev/corsair/pull/2834) | fix(swift): preserve plus signs in connection status tenant IDs |
| 2026-12-02 | [yorukot/superfile#1712](https://github.com/yorukot/superfile/pull/1712) | fix(helpmenu): keep cursor visible when skipping section headings |
| 2026-12-02 | [kubevirt/kubevirt#19836](https://github.com/kubevirt/kubevirt/pull/19836) | virtctl: Correct evacuate-cancel help |
| 2026-12-01 | [flameshot-org/flameshot#5059](https://github.com/flameshot-org/flameshot/pull/5059) | Fix first text edit being discarded after double-click |
| 2026-12-01 | [libuv/libuv#5477](https://github.com/libuv/libuv/pull/5477) | darwin: use mach_continuous_time for uv_uptime |
| 2026-12-01 | [d2lang/d2#3140](https://github.com/d2lang/d2/pull/3140) | d2ir: Preserve connection glob style order |
| 2026-12-01 | [aws/aws-cdk#39660](https://github.com/aws/aws-cdk/pull/39660) | docs(sns): use MESSAGE_GROUP in the high throughput FIFO example |
| 2026-12-01 | [stride3d/stride#4121](https://github.com/stride3d/stride/pull/4121) | fix(core): unload assets by URL reference |
| 2026-12-01 | [typeorm/typeorm#13061](https://github.com/typeorm/typeorm/pull/13061) | fix: keep entities when a partial select returns only null values |
| 2026-12-01 | [thu-ml/tianshou#1331](https://github.com/thu-ml/tianshou/pull/1331) | Preserve single-frame observations in Atari and VizDoom examples |
| 2026-12-01 | [dotnet/BenchmarkDotNet#3347](https://github.com/dotnet/BenchmarkDotNet/pull/3347) | fix: Update contributor test commands for .NET 11 |
| 2026-11-30 | [radareorg/radare2#27611](https://github.com/radareorg/radare2/pull/27611) | Fix #27605 - Honor Zydis ENTER nesting ##arch |
| 2026-11-30 | [QwikDev/qwik#9599](https://github.com/QwikDev/qwik/pull/9599) | fix(router): use the page manifest hash for immutable SSG loader files |
| 2026-11-30 | [Flagsmith/flagsmith#9193](https://github.com/Flagsmith/flagsmith/pull/9193) | fix(Experiments): Experiments page says "Data warehouse not configured" when the user only lacks environment admin |
| 2026-11-30 | [meta/infer#2305](https://github.com/meta/infer/pull/2305) | [infer][tests] preserve child exit status in testlock |
| 2026-11-30 | [lancedb/lancedb#5167](https://github.com/lancedb/lancedb/pull/5167) | fix(nodejs): reject fractional branch versions |
| 2026-11-30 | [superradcompany/microsandbox#2152](https://github.com/superradcompany/microsandbox/pull/2152) | fix(registry): treat empty credential helper response as no credentials |
| 2026-11-30 | [codewhale-hq/Codewhale#7577](https://github.com/codewhale-hq/Codewhale/pull/7577) | fix(tui): preserve angle-bracketed Markdown hyperlinks |
| 2026-11-30 | [keepassxreboot/keepassxc#14088](https://github.com/keepassxreboot/keepassxc/pull/14088) | Show stored times in local time in reports, preview and health check |
| 2026-11-30 | [gofr-dev/gofr#4621](https://github.com/gofr-dev/gofr/pull/4621) | fix(http): bind whole-number JSON values to float fields in forms |
| 2026-11-30 | [getgrav/grav#4431](https://github.com/getgrav/grav/pull/4431) | Fix collection sorts with different sort flags |
| 2026-11-29 | [preactjs/preact#5419](https://github.com/preactjs/preact/pull/5419) | Type onFormData callbacks with FormDataEvent |
| 2026-11-29 | [winsw/winsw#1559](https://github.com/winsw/winsw/pull/1559) | docs: update shared directory mapping samples |
| 2026-11-29 | [xtool-org/xtool#483](https://github.com/xtool-org/xtool/pull/483) | build: let cacheless Netlify deploys proceed |
| 2026-11-29 | [realm/SwiftLint#6988](https://github.com/realm/SwiftLint/pull/6988) | Speed up Xcode script input discovery |
| 2026-11-28 | [ReactiveX/RxJava#8407](https://github.com/ReactiveX/RxJava/pull/8407) | 4.x: Fix Streamable.timeout missing deadlines during synchronous pulls |
| 2026-11-28 | [ReactiveX/RxJava#8406](https://github.com/ReactiveX/RxJava/pull/8406) | 4.x: Fix Streamable.takeUntil missing stop signals with synchronous sources |
| 2026-11-28 | [axios/axios#11507](https://github.com/axios/axios/pull/11507) | docs: clarify timeout error codes by adapter |
| 2026-11-28 | [rtk-ai/rtk#5057](https://github.com/rtk-ai/rtk/pull/5057) | docs(tracking): correct weekly aggregation boundaries |
| 2026-11-27 | [imaNNeo/fl_chart#2175](https://github.com/imaNNeo/fl_chart/pull/2175) | fix: Draw touched dots above touch lines |
| 2026-11-27 | [facebookexperimental/semcode#155](https://github.com/facebookexperimental/semcode/pull/155) | callchain: account for outgoing dispatches in the isolation summary |
| 2026-11-27 | [dmlc/xgboost#12849](https://github.com/dmlc/xgboost/pull/12849) | [metric] Fix tweedie-nloglik at rho=1 |
| 2026-11-27 | [arc53/DocsGPT#3358](https://github.com/arc53/DocsGPT/pull/3358) | fix(parser): read UTF-8 JSON files with a byte order mark |
| 2026-11-27 | [facebookresearch/autoform-bot#875](https://github.com/facebookresearch/autoform-bot/pull/875) | Docs: explain how to launch the work loop from a checkout |
| 2026-11-26 | [react/yoga#2075](https://github.com/react/yoga/pull/2075) | Check the inline range before casting style values to int32 |
| 2026-11-26 | [facebookresearch/nevergrad#1730](https://github.com/facebookresearch/nevergrad/pull/1730) | Store NumPy scalars as Python values in ParametersLogger.load_flattened |
| 2026-11-26 | [dotnet/msbuild#15671](https://github.com/dotnet/msbuild/pull/15671) | Honor central logger requests for task input events |
| 2026-11-26 | [react/metro#2215](https://github.com/react/metro/pull/2215) | metro-transform-plugins: Fix constant folding of shadowed undefined |
| 2026-11-26 | [bytebase/bytebase#22239](https://github.com/bytebase/bytebase/pull/22239) | fix(frontend): preserve milliseconds in created-time filters |
| 2026-11-25 | [OrchardCMS/OrchardCore#20345](https://github.com/OrchardCMS/OrchardCore/pull/20345) | Apply the selected Elasticsearch analyzer when indexing text fields |
| 2026-11-25 | [meta/taste-tester#204](https://github.com/meta/taste-tester/pull/204) | Keep ref file keys unique when updating Taste Tester state |
| 2026-11-25 | [facebookresearch/MHR#122](https://github.com/facebookresearch/MHR/pull/122) | Find the requested LOD in the default asset folders |
| 2026-11-25 | [Lightning-AI/pytorch-lightning#22030](https://github.com/Lightning-AI/pytorch-lightning/pull/22030) | docs: say `fast_dev_run=True` runs one batch in the debugging guide |
| 2026-11-25 | [Lightning-AI/pytorch-lightning#22029](https://github.com/Lightning-AI/pytorch-lightning/pull/22029) | docs: fix the default `devices` example in the Fabric arguments page |
| 2026-11-25 | [apple/swift-nio#3802](https://github.com/apple/swift-nio/pull/3802) | Explain event loop precondition failures |
| 2026-11-25 | [software-mansion/react-native-screens#5179](https://github.com/software-mansion/react-native-screens/pull/5179) | docs: use sheetLargestUndimmedDetentIndex and `last` in library authors guide |
| 2026-11-25 | [nextai-translator/nextai-translator#1962](https://github.com/nextai-translator/nextai-translator/pull/1962) | fix: honor the default target for Chinese input |
| 2026-11-25 | [cocos/cocos-engine#19282](https://github.com/cocos/cocos-engine/pull/19282) | docs: correct Texture2D mip level and TiledMap asset @default tags |
| 2026-11-24 | [MapsterMapper/Mapster#1041](https://github.com/MapsterMapper/Mapster/pull/1041) | fix: dispose enumerators in collection mappings |
| 2026-11-24 | [OrchardCMS/OrchardCore#20337](https://github.com/OrchardCMS/OrchardCore/pull/20337) | Fix the 404 when adding a sitemap source from a lowercase URL |
| 2026-11-24 | [emberjs/ember.js#21785](https://github.com/emberjs/ember.js/pull/21785) | [DOC] Fix router location and cancelRouterSetup docs |
| 2026-11-24 | [brndnmtthws/conky#2543](https://github.com/brndnmtthws/conky/pull/2543) | fix: install the gedit syntax definition (#2195) |
| 2026-11-24 | [realm/SwiftLint#6970](https://github.com/realm/SwiftLint/pull/6970) | Document selecting individual custom rules in `only_rules` |
| 2026-11-24 | [software-mansion/react-native-reanimated#11236](https://github.com/software-mansion/react-native-reanimated/pull/11236) | docs(withSpring): fix clamp type and description |
| 2026-11-24 | [firebase/flutterfire#19006](https://github.com/firebase/flutterfire/pull/19006) | fix(firebase_data_connect): preserve leading zeros in timestamp fractions |
| 2026-11-24 | [bytebase/bytebase#22202](https://github.com/bytebase/bytebase/pull/22202) | fix(action): honor check-release on Azure Pipelines |
| 2026-11-23 | [meta/taste-tester#203](https://github.com/meta/taste-tester/pull/203) | Include Logging in State for instance logger calls |
| 2026-11-23 | [felangel/bloc#4911](https://github.com/felangel/bloc/pull/4911) | docs(hydrated_bloc): fix custom storage examples in README |
| 2026-11-23 | [xournalpp/xournalpp#7945](https://github.com/xournalpp/xournalpp/pull/7945) | Fix the LuaGObject library path command in the macOS build guide |
| 2026-11-23 | [prowler-cloud/prowler#13514](https://github.com/prowler-cloud/prowler/pull/13514) | fix(aws): evaluate Redshift automated snapshot retention |
| 2026-11-23 | [Farama-Foundation/Gymnasium#1872](https://github.com/Farama-Foundation/Gymnasium/pull/1872) | Fix legacy Gym compatibility instructions in README.md |
| 2026-11-22 | [ratatui/ratatui#2902](https://github.com/ratatui/ratatui/pull/2902) | docs(chart): fix default axis and legend constraint docs |
| 2026-11-21 | [oxc-project/oxc#28962](https://github.com/oxc-project/oxc/pull/28962) | fix(linter): escape file and rule names in checkstyle and junit reporters |
| 2026-11-21 | [keploy/keploy#5218](https://github.com/keploy/keploy/pull/5218) | fix(normalize): honour --test-run and normalize.testReport |
| 2026-11-21 | [meta/zstd#4916](https://github.com/meta/zstd/pull/4916) | cli: fix --memlimit-decompress= argument parsing |
| 2026-11-19 | [google/closure-compiler#4389](https://github.com/google/closure-compiler/pull/4389) | Name the current renaming report flags in their conflict errors |
| 2026-11-19 | [metallb/metallb#3186](https://github.com/metallb/metallb/pull/3186) | docs: source address does not fall back in native BGP mode |
| 2026-11-17 | [OpenAPITools/openapi-generator#25701](https://github.com/OpenAPITools/openapi-generator/pull/25701) | [ruby-nextgen] Fix exploded form-style map query parameters |
| 2026-11-17 | [QwikDev/qwik#9503](https://github.com/QwikDev/qwik/pull/9503) | fix(core): keep projected content in place when a preceding key changes |
| 2026-11-17 | [nrwl/nx#37585](https://github.com/nrwl/nx/pull/37585) | docs(bundling): fix esbuild executor main and format descriptions |
| 2026-11-16 | [react/react-strict-dom#529](https://github.com/react/react-strict-dom/pull/529) | fix: Correct native matrix translation indices |
| 2026-11-16 | [ohmyzsh/ohmyzsh#14138](https://github.com/ohmyzsh/ohmyzsh/pull/14138) | docs(drush): fix `drdmp` expansion |
| 2026-11-16 | [codex-team/editor.js#3050](https://github.com/codex-team/editor.js/pull/3050) | fix(blocks): trigger onChange for insertMany |
| 2026-11-16 | [nextai-translator/nextai-translator#1956](https://github.com/nextai-translator/nextai-translator/pull/1956) | fix(deepseek): honor the thinking toggle |
| 2026-11-15 | [o3de/o3de#20281](https://github.com/o3de/o3de/pull/20281) | Fix edit-project-properties crash when the project is given by name |
| 2026-11-13 | [pylint-dev/pylint#11795](https://github.com/pylint-dev/pylint/pull/11795) | Correct configuration file discovery documentation |
| 2026-11-13 | [vitessio/vitess#22056](https://github.com/vitessio/vitess/pull/22056) | vttablet: drop the wrong REPLICA default from --init-tablet-type help |
| 2026-11-13 | [prometheus/prometheus#19867](https://github.com/prometheus/prometheus/pull/19867) | docs: document global metric_name_escaping_scheme |
| 2026-11-13 | [super-productivity/super-productivity#11581](https://github.com/super-productivity/super-productivity/pull/11581) | docs(env): drop nonexistent getEnvOrDefault from env helper examples |
| 2026-11-12 | [plotly/dash#4126](https://github.com/plotly/dash/pull/4126) | Fix dcc.Upload contents and dcc.Geolocation position docstrings |
| 2026-11-12 | [AntennaPod/AntennaPod#8899](https://github.com/AntennaPod/AntennaPod/pull/8899) | Keep text after a second colon in SRT transcripts |
| 2026-11-12 | [cri-o/cri-o#10535](https://github.com/cri-o/cri-o/pull/10535) | docs: use integer values in workload and tracing config examples |
| 2026-11-12 | [meta/stylex#2036](https://github.com/meta/stylex/pull/2036) | [docs] Fix the css-only dev import in the Waku and RedwoodSDK guides |
| 2026-11-12 | [puppeteer/puppeteer#15744](https://github.com/puppeteer/puppeteer/pull/15744) | docs: correct browser download environment variable comments |
| 2026-11-12 | [tokio-rs/axum#3989](https://github.com/tokio-rs/axum/pull/3989) | docs: point README MSRV sections at rust-version |
| 2026-11-12 | [PrefectHQ/prefect#23801](https://github.com/PrefectHQ/prefect/pull/23801) | Fix broken examples in the store-flow-code guide |
| 2026-11-11 | [coredns/coredns#8576](https://github.com/coredns/coredns/pull/8576) | plugin/metrics: document the tls option |
| 2026-11-11 | [likec4/likec4#3514](https://github.com/likec4/likec4/pull/3514) | docs: name the dynamic and deployment views in the organize examples |
| 2026-11-11 | [Alamofire/Alamofire#4056](https://github.com/Alamofire/Alamofire/pull/4056) | Fix DataStreamRequest API names in AdvancedUsage.md |
| 2026-11-11 | [react/react-native#59916](https://github.com/react/react-native/pull/59916) | Fix Animated.sequence reset after the sequence finishes |
| 2026-11-11 | [react/react-native-website#5324](https://github.com/react/react-native-website/pull/5324) | fix(remark-snackplayer): avoid double-decoding metadata |
| 2026-11-10 | [grommet/grommet#8231](https://github.com/grommet/grommet/pull/8231) | Fix RangeSelector onChange type |
| 2026-11-10 | [mealie-recipes/mealie#9078](https://github.com/mealie-recipes/mealie/pull/9078) | docs: fix OIDC_USER_GROUP description and OIDC group links |
| 2026-11-10 | [goreleaser/goreleaser#7289](https://github.com/goreleaser/goreleaser/pull/7289) | docs: .ArtifactPath is not always an absolute path |
| 2026-11-10 | [react/react-native#59901](https://github.com/react/react-native/pull/59901) | Remove incorrect underlayColor requirement from TouchableHighlight activeOpacity docs |
| 2026-11-10 | [tortoise/tortoise-orm#2411](https://github.com/tortoise/tortoise-orm/pull/2411) | docs: fix relation accessors in model and query examples |
| 2026-11-10 | [multica-ai/multica#10234](https://github.com/multica-ai/multica/pull/10234) | MUL-8897: docs(config): document zero-duration watchdog overrides |
| 2026-11-10 | [SigmaHQ/sigma#6583](https://github.com/SigmaHQ/sigma/pull/6583) | chore: fix THOR config path in test_rules.py and two broken README rule links |
| 2026-11-10 | [Canner/WrenAI#2850](https://github.com/Canner/WrenAI/pull/2850) | docs(core): correct plaintext credentials claim for profiles.yml |
| 2026-11-09 | [youki-dev/youki#3878](https://github.com/youki-dev/youki/pull/3878) | docs(liboci-cli): mark features and update in the command tables |
| 2026-11-09 | [career-ops-hq/career-ops#6773](https://github.com/career-ops-hq/career-ops/pull/6773) | docs(automation): correct profile keys in the triage prompt |
| 2026-11-09 | [vimeo/psalm#13481](https://github.com/vimeo/psalm/pull/13481) | docs: correct resolveFromConfigFile default and cacheDirectory note |
| 2026-11-09 | [microsoft/vscode-docs#10611](https://github.com/microsoft/vscode-docs/pull/10611) | Correct terminal confirmOnExit description |
| 2026-11-09 | [BabylonJS/Babylon.js#19126](https://github.com/BabylonJS/Babylon.js/pull/19126) | Fix JSDoc defaults that disagree with the code |
| 2026-11-09 | [beekeeper-studio/beekeeper-studio#5048](https://github.com/beekeeper-studio/beekeeper-studio/pull/5048) | fix: correct workspace sync comment and mysql/mariadb connect timeout default |
| 2026-11-09 | [AlaSQL/alasql#2971](https://github.com/AlaSQL/alasql/pull/2971) | Preserve the ELSE branch when serializing IF statements |
| 2026-11-09 | [traefik/traefik#13991](https://github.com/traefik/traefik/pull/13991) | Fix TOML examples and StatsD defaults in metrics reference |
| 2026-11-09 | [onevcat/Kingfisher#2613](https://github.com/onevcat/Kingfisher/pull/2613) | Fix CacheSerializer and ImageProcessor signatures in DocC examples |
| 2026-11-09 | [rrousselGit/riverpod#4982](https://github.com/rrousselGit/riverpod/pull/4982) | Fix the documented default retry limit and exclusions |
| 2026-11-09 | [optuna/optuna#6953](https://github.com/optuna/optuna/pull/6953) | Fix imports in the artifact tutorial `Boto3ArtifactStore` example |
| 2026-11-09 | [ghostfolio/ghostfolio#8429](https://github.com/ghostfolio/ghostfolio/pull/8429) | Bugfix/arguments of Prisma migration command in DEVELOPMENT.md |
| 2026-11-09 | [pyodide/pyodide#6532](https://github.com/pyodide/pyodide/pull/6532) | DOCS Await loadPyodide in the js-api instanceof example |
| 2026-11-09 | [MudBlazor/MudBlazor#14147](https://github.com/MudBlazor/MudBlazor/pull/14147) | Docs: Correct default values in API remarks |
| 2026-11-08 | [ImageMagick/ImageMagick#9106](https://github.com/ImageMagick/ImageMagick/pull/9106) | Remove -support from the magick usage text, magick does not accept it |
| 2026-11-08 | [bkaradzic/bgfx#4130](https://github.com/bkaradzic/bgfx/pull/4130) | docs: use current make targets in build instructions |
| 2026-11-08 | [rollup/rollup#6639](https://github.com/rollup/rollup/pull/6639) | List --interop modes in CLI help instead of --no-interop |
| 2026-11-08 | [wezterm/wezterm#8280](https://github.com/wezterm/wezterm/pull/8280) | docs: fix ssh_backend heading to use the valid LibSsh value |
| 2026-11-07 | [envoyproxy/envoy#48700](https://github.com/envoyproxy/envoy/pull/48700) | zstd: correct chunk_size and qatzstd level defaults in api docs |
| 2026-11-07 | [LazyVim/LazyVim#7287](https://github.com/LazyVim/LazyVim/pull/7287) | docs(options): list snacks as a valid lazyvim_picker value |
| 2026-11-06 | [jellyfin/jellyfin#18184](https://github.com/jellyfin/jellyfin/pull/18184) | Fix env var for disabling web client hosting in README |
| 2026-11-05 | [rclone/rclone#10014](https://github.com/rclone/rclone/pull/10014) | b2,s3,azurefiles,drive: fix flag names in option help |
| 2026-11-03 | [grafana/k6#6581](https://github.com/grafana/k6/pull/6581) | Add the missing script argument to two k6 run help examples |
| 2026-11-01 | [cert-manager/cert-manager#9389](https://github.com/cert-manager/cert-manager/pull/9389) | docs(helm): update feature gates list in values.yaml to v1.21.0 |
| 2026-10-30 | [rapid7/metasploit-framework#21967](https://github.com/rapid7/metasploit-framework/pull/21967) | Fix option defaults and names in five module docs |
| 2026-10-29 | [solidjs/solid#4102](https://github.com/solidjs/solid/pull/4102) | docs(universal): check nodeType in the README isTextNode example |
| 2026-10-29 | [huggingface/lerobot#5089](https://github.com/huggingface/lerobot/pull/5089) | docs(eo1): update chunk_size and n_action_steps defaults to 16 |
| 2026-10-28 | [NativeScript/NativeScript#11585](https://github.com/NativeScript/NativeScript/pull/11585) | docs: fix stale unit-test anchors and API reference build command |
| 2026-10-28 | [fastlane/fastlane#30324](https://github.com/fastlane/fastlane/pull/30324) | [action][push_to_git_remote] Fix example comments for default branch and local_branch alias |
| 2026-10-25 | [helm/helm#32807](https://github.com/helm/helm/pull/32807) | docs(cmd): correct list --max and HELM_COLOR help text |
| 2026-10-20 | [gitbutlerapp/gitbutler#16041](https://github.com/gitbutlerapp/gitbutler/pull/16041) | but-sdk: fix stale export name in README example |
| 2026-10-16 | [jdx/mise#14552](https://github.com/jdx/mise/pull/14552) | docs: say OpenTelemetry export and spinel installs need experimental |
| 2026-10-16 | [pnpm/pnpm#16959](https://github.com/pnpm/pnpm/pull/16959) | docs: fix stale usage examples in six package READMEs |
| 2026-10-15 | [gatsbyjs/gatsby#39695](https://github.com/gatsbyjs/gatsby/pull/39695) | docs: fix dead link in adding-forms guide |
| 2026-10-15 | [aquasecurity/trivy#11347](https://github.com/aquasecurity/trivy/pull/11347) | docs(misconf): fix flags in custom schema examples |
| 2026-10-15 | [prefix-dev/pixi#7086](https://github.com/prefix-dev/pixi/pull/7086) | docs: [project] is the deprecated alias for [workspace], not the reverse |
| 2026-10-14 | [quickwit-oss/tantivy#3130](https://github.com/quickwit-oss/tantivy/pull/3130) | Fix stale JSON range query note and ARCHITECTURE.md link |
| 2026-10-14 | [kubernetes/minikube#23797](https://github.com/kubernetes/minikube/pull/23797) | docs: Fix make target in auto-pause CPU benchmark README |
| 2026-10-03 | [cython/cython#8009](https://github.com/cython/cython/pull/8009) | Docs: unraisable_tracebacks defaults to True |
| 2026-10-03 | [psf/black#5465](https://github.com/psf/black/pull/5465) | docs: include .py in the default --include list |
| 2026-10-02 | [EbookFoundation/free-programming-books#13489](https://github.com/EbookFoundation/free-programming-books/pull/13489) | Fix dead Full Stack Open React Native course link |
| 2026-10-01 | [vuetifyjs/vuetify#23234](https://github.com/vuetifyjs/vuetify/pull/23234) | docs(README): link the code of conduct by absolute URL |
| 2026-10-01 | [gofiber/fiber#4730](https://github.com/gofiber/fiber/pull/4730) | 📒 docs: fix Redirect flash-message examples and Back/With signatures |
| 2026-10-01 | [siyuan-note/siyuan#20031](https://github.com/siyuan-note/siyuan/pull/20031) | :memo: Remove dead model/tabs.go link from the tab block docs |
| 2026-10-01 | [expo/expo#50892](https://github.com/expo/expo/pull/50892) | [cli] Fix global mocks link in README |
| 2026-10-01 | [pixijs/pixijs#12269](https://github.com/pixijs/pixijs/pull/12269) | fix: correct TilingSprite texture, width and height defaults |
| 2026-09-30 | [go-gitea/gitea#39500](https://github.com/go-gitea/gitea/pull/39500) | docs: correct three stale defaults in app.example.ini |
| 2026-09-30 | [huggingface/datasets#8694](https://github.com/huggingface/datasets/pull/8694) | [docs] Fix HF_HOME example in cache guide |
| 2026-09-30 | [nestjs/nest#17917](https://github.com/nestjs/nest/pull/17917) | docs(core): fix resolve() @returns tags to match their Promise signatures |
| 2026-09-29 | [coder/code-server#8024](https://github.com/coder/code-server/pull/8024) | docs(helm): sync values table and badges with the chart |
| 2026-09-29 | [gin-gonic/gin#4861](https://github.com/gin-gonic/gin/pull/4861) | docs: fix SecureJSON default prefix and default-binding example output |
| 2026-09-29 | [dotnet/runtime#134735](https://github.com/dotnet/runtime/pull/134735) | Remove internal DisableDynamicEngine switch from feature switch docs |
| 2026-09-28 | [microsoft/playwright#42976](https://github.com/microsoft/playwright/pull/42976) | docs(test): fix the --update-source-method signature |
| 2026-09-28 | [mrdoob/three.js#34700](https://github.com/mrdoob/three.js/pull/34700) | Docs: Fix incorrect `@default` values. |
| 2026-09-28 | [angular/angular#70981](https://github.com/angular/angular/pull/70981) | docs: remove enableLegacyTemplate from compiler options reference |
| 2026-09-28 | [TryGhost/Ghost#30960](https://github.com/TryGhost/Ghost/pull/30960) | Fixed reset data command in Tinybird scripts README |
| 2026-09-28 | [serverless/serverless#13900](https://github.com/serverless/serverless/pull/13900) | docs: make the invoke data.json examples valid JSON |
| 2026-09-28 | [TheWidlarzGroup/react-native-video#5141](https://github.com/TheWidlarzGroup/react-native-video/pull/5141) | docs(video-view): fix onPictureInPictureChange/onFullscreenChange payload types |
| 2026-09-28 | [argoproj/argo-workflows#17084](https://github.com/argoproj/argo-workflows/pull/17084) | docs(sdks): remove dead links from Go and Java SDK READMEs |
| 2026-09-28 | [pymc-devs/pymc#8456](https://github.com/pymc-devs/pymc/pull/8456) | DOC: remove progressbar_theme from compute_deterministics docstring |
| 2026-09-27 | [onnx/onnx#8496](https://github.com/onnx/onnx/pull/8496) | docs(version_converter): fix the C++ ConvertVersion signature |
| 2026-09-27 | [prometheus/alertmanager#5591](https://github.com/prometheus/alertmanager/pull/5591) | docs: fix rocketchat_config defaults and field types |
| 2026-09-27 | [python-pillow/Pillow#10065](https://github.com/python-pillow/Pillow/pull/10065) | Update ImageDraw signatures in docs |
| 2026-09-27 | [apache/datafusion#25666](https://github.com/apache/datafusion/pull/25666) | docs: point proto CONTRIBUTING at proto-models/gen |
| 2026-09-27 | [celery/celery#10710](https://github.com/celery/celery/pull/10710) | Docs: broker_heartbeat_checkrate default is 3.0, not 2.0 |
| 2026-09-26 | [graphql/graphiql#4564](https://github.com/graphql/graphiql/pull/4564) | docs: fix broken Next.js example link in the v5 migration guide |
| 2026-09-26 | [lldap/lldap#1508](https://github.com/lldap/lldap/pull/1508) | docker: document the "::" default for ldap_host and http_host |
| 2026-09-26 | [NG-ZORRO/ng-zorro-antd#9989](https://github.com/NG-ZORRO/ng-zorro-antd/pull/9989) | docs: fix stale table/collapse API docs and space compact demo casing |
| 2026-09-26 | [ClickHouse/ClickHouse#121999](https://github.com/ClickHouse/ClickHouse/pull/121999) | Fix stale tool paths in the testing guide |
| 2026-09-25 | [linkerd/linkerd2#15682](https://github.com/linkerd/linkerd2/pull/15682) | docs: fix stale chart and workflow paths |
| 2026-09-25 | [holoviz/panel#8773](https://github.com/holoviz/panel/pull/8773) | docs: fix broken relative links in how-to guides |
| 2026-09-25 | [angular/angular-cli#34167](https://github.com/angular/angular-cli/pull/34167) | fix(@angular/cli): skip components with a change detection strategy in the zoneless migration tool |
| 2026-09-25 | [marimo-team/marimo#10989](https://github.com/marimo-team/marimo/pull/10989) | docs: fix quickstart anchors in Spanish and Chinese READMEs |
| 2026-09-25 | [ionic-team/ionic-framework#31482](https://github.com/ionic-team/ionic-framework/pull/31482) | docs(vue): fix dead links in vue testing docs and README |
| 2026-09-25 | [angular/components#33869](https://github.com/angular/components/pull/33869) | docs: fix two broken links in guides and google-maps README |
| 2026-09-25 | [prometheus/client_golang#2135](https://github.com/prometheus/client_golang/pull/2135) | testutil/promlint: fix "mibi" unit prefix to "mebi" |
| 2026-09-25 | [defold/defold#13300](https://github.com/defold/defold/pull/13300) | Fix broken relative links in the engine docs |
| 2026-09-25 | [FreshRSS/FreshRSS#9348](https://github.com/FreshRSS/FreshRSS/pull/9348) | docs: fix dead section anchors in English First steps guide |
| 2026-09-25 | [ant-design/ant-design#59388](https://github.com/ant-design/ant-design/pull/59388) | docs: remove stray editor link from visualization page spec |
| 2026-09-24 | [velero-io/velero#10580](https://github.com/velero-io/velero/pull/10580) | docs: fix --use-volume-snapshots=false in Tencent Cloud guide |
| 2026-09-24 | [gitkraken/vscode-gitlens#5892](https://github.com/gitkraken/vscode-gitlens/pull/5892) | Fixes #5891 - Updates stale paths and anchors in contributor docs |
| 2026-09-24 | [vuejs/vitepress#5469](https://github.com/vuejs/vitepress/pull/5469) | docs: fix algolia i18n anchor in i18n guides |
| 2026-09-24 | [dotnet/maui#38850](https://github.com/dotnet/maui/pull/38850) | docs: fix Helix queues and device-test pipeline path in DevelopmentTips |
| 2026-09-24 | [ionic-team/ionic-framework#31480](https://github.com/ionic-team/ionic-framework/pull/31480) | docs(angular): fix source paths in component guide |
| 2026-09-24 | [serverless/serverless#13896](https://github.com/serverless/serverless/pull/13896) | docs(appsync): add missing Substitutions page |
| 2026-09-24 | [angular/angular-cli#34161](https://github.com/angular/angular-cli/pull/34161) | docs: fix stale Bazel test targets and toolchain versions |
| 2026-09-24 | [grafana/loki#24726](https://github.com/grafana/loki/pull/24726) | docs: Fix README links left stale by the SSD targets removal 🤖🤖🤖 |
| 2026-09-24 | [dragonflydb/dragonfly#8383](https://github.com/dragonflydb/dragonfly/pull/8383) | docs(replication): describe current backlog retention flags |
| 2026-09-24 | [plotly/plotly.py#5774](https://github.com/plotly/plotly.py/pull/5774) | docs: fix stale test path and updateplotlyjsdev description in CONTRIBUTING |
| 2026-09-24 | [sveltejs/kit#17199](https://github.com/sveltejs/kit/pull/17199) | chore: add missing adapter-bun LICENSE, fix single-file test command in AGENTS.md |
| 2026-09-24 | [ankitects/anki#5678](https://github.com/ankitects/anki/pull/5678) | docs: minimum Python for the pylib/aqt packages is 3.10 |
| 2026-09-24 | [docling-project/docling#4360](https://github.com/docling-project/docling/pull/4360) | docs: add missing imports to the custom VLM example |
| 2026-09-24 | [grafana/alloy#7213](https://github.com/grafana/alloy/pull/7213) | docs: Fix broken links in component reference |
| 2026-09-24 | [logseq/logseq#13405](https://github.com/logseq/logseq/pull/13405) | fix(docs): repoint stale links in libs and scripts READMEs |
| 2026-09-24 | [velero-io/velero#10573](https://github.com/velero-io/velero/pull/10573) | Fix broken links in design docs |
| 2026-09-24 | [apache/doris#68459](https://github.com/apache/doris/pull/68459) | [doc](fe-sql-parser) Fix CLI jar name and Java version in README |
| 2022-09-02 | [hassanasad/ngx-signature-pad#7](https://github.com/hassanasad/ngx-signature-pad/pull/7) | Add Demo Project |
| 2021-03-28 | [falsy/clean-architecture-for-frontend#71](https://github.com/falsy/clean-architecture-for-frontend/pull/71) | fixed spelling |
| 2020-06-19 | [firstcontributions/first-contributions#28081](https://github.com/firstcontributions/first-contributions/pull/28081) | Add Zain Qureshi |
