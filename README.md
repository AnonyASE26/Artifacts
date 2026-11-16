## Preparation

1. Clone repository
    ```shell
    git clone https://github.com/AnonyICSE27/Artifacts
    ```

2. Prepare conda environment
    * Create: ```conda create --name secb_vr python=3.12.11```
    * Install libraries for this env
        * swe-rex==1.3.0
        * datasets==4.0.0
        * openai==2.6.1
        * tenacity==9.1.2
        * dacite==1.9.2
        * docker==7.1.0
        * libclang==18.1.1
        * langchain==0.3.26
        * langchain-core==0.3.68
        * langchain-openai==0.3.27
        * llm-sandbox==0.3.21
    * See [secb_vr_env.yml](./secb_vr_env.yml) for details

3. Prepare runtime dependencies

    * Refer to [runtime/README.md](./runtime/README.md) to prepare our runtime dependencies.
    * Refer to [clangd_language_server/README.md](./Agent4AVR/repo_toolkit/multilspy/language_servers/clangd_language_server/README.md) to prepare clangd executable.
    * Refer to [gpac/README.md](./SEC-bench+/functional_testing_scripts/gpac/README.md) to prepare artifacts for test suite of gpac.


4. Prepare Configuration Files

    * Configure the LLM and embedding model settings in [llm_config.json](./configs/llm_configs.json) and [embed_config.json](./configs/embed_configs.json)

## Run Issue Resolution on SEC-bench+

### SEC-bench+ Lite (80-instances subset)

```shell
conda activate secb_vr
./launch.sh deepseek-chat /path/to/output_dir --instances :80  # or o3-mini, gpt-4o, ...
```

### SEC-bench+ Full (200-instances fullset)

```shell
conda activate secb_vr
./launch.sh deepseek-chat /path/to/output_dir --instances :200  # or o3-mini, gpt-4o, ...
```

## Run Patch Validation on SEC-bench+

### Transform our output to SWE-Agent format

```shell
conda activate secb_vr
python tools/transform_output_swea_format.py -d /path/to/output_dir -o /path/to/pred_dir --slice :80  # or :200
```

### Run evaluation using SEC-bench+ evaluation script

```shell
conda activate secb_vr
python SEC-bench+/validate_patches.py \
    --resume \
    --verbose \
    --slice :80 or :200 \
    --workers 1 or more \
    --preds /path/to/pred_dir/preds.json
```

The evaluation results will be saved in the directory `/path/to/pred_dir/preds_validation_results.{json,csv}`.

## Appendix

### I. Real-World Issues Resolved by Our Tool

We submitted 54 pull requests. Among them, 31 receive maintainer responses, while 23 remain open without a response. Of the 31 responded PRs, 20 (64.5%) receive positive feedback: 16 are merged, one is approved, and three are acknowledged by maintainers who independently fix the issues. In two acknowledged cases, follow-up PRs credit and build on our diagnosis; the third adopts a different fix. Of the remaining 11 PRs, seven are under review and four are closed following maintainer feedback.

| Project | Vulnerability Type | Issue ID | PR ID | PR Status |
| :--- | :--- | :--- | :--- | :--- |
| liblouis/liblouis | Memory leak | [#1902](https://github.com/liblouis/liblouis/issues/1902) | [#1920](https://github.com/liblouis/liblouis/pull/1920) | **Merged** |
| liblouis/liblouis | Stack buffer overflow | [#1871](https://github.com/liblouis/liblouis/issues/1871) | [#1921](https://github.com/liblouis/liblouis/pull/1921) | **Merged** |
| liblouis/liblouis | Stack buffer overflow | [#1859](https://github.com/liblouis/liblouis/issues/1859) | [#1922](https://github.com/liblouis/liblouis/pull/1922) | **Merged** |
| liblouis/liblouis | Heap buffer overflow | [#1924](https://github.com/liblouis/liblouis/issues/1924) | [#1925](https://github.com/liblouis/liblouis/pull/1925) | **Merged** |
| assimp/assimp | Heap buffer Overflow | [#6461](https://github.com/assimp/assimp/issues/6461) | [#6475](https://github.com/assimp/assimp/pull/6475) | **Merged** |
| uclouvain/openjpeg | Heap buffer Overflow | [#1620](https://github.com/uclouvain/openjpeg/issues/1620) | [#1621](https://github.com/uclouvain/openjpeg/pull/1621) | **Merged** |
| prideout/par | Memory leak | [#61](https://github.com/prideout/par/issues/61) | [#66](https://github.com/prideout/par/pull/66) | **Merged** |
| brechtsanders/xlsxio | Integer underflow | [#150](https://github.com/brechtsanders/xlsxio/issues/150) | [#152](https://github.com/brechtsanders/xlsxio/pull/152) | **Merged** |
| trilinos/Trilinos | Heap buffer overflow | [#15712](https://github.com/trilinos/Trilinos/issues/15712) | [#15723](https://github.com/trilinos/Trilinos/pull/15723) | **Merged** |
| assimp/assimp | Heap buffer overflow | [#6629](https://github.com/assimp/assimp/issues/6629) | [#6886](https://github.com/assimp/assimp/pull/6886) | **Merged** |
| vstakhov/libucl | Memory leak | [#340](https://github.com/vstakhov/libucl/issues/340) | [#403](https://github.com/vstakhov/libucl/pull/403) | **Merged** |
| vstakhov/libucl | Memory leak | [#345](https://github.com/vstakhov/libucl/issues/345) | [#405](https://github.com/vstakhov/libucl/pull/405) | **Merged** |
| vstakhov/libucl | SEGV | [#384](https://github.com/vstakhov/libucl/issues/384) | [#404](https://github.com/vstakhov/libucl/pull/404) | **Merged** |
| khronosgroup/glslang | Null pointer dereference | [#4093](https://github.com/khronosgroup/glslang/issues/4093) | [#4447](https://github.com/khronosgroup/glslang/pull/4447) | **Merged** |
| HDFGroup/hdf5 | Stack overflow | [#6403](https://github.com/HDFGroup/hdf5/issues/6403) | [#6685](https://github.com/HDFGroup/hdf5/pull/6685) | **Merged** |
| khronosgroup/glslang | SEGV | [#4288](https://github.com/khronosgroup/glslang/issues/4288) | [#4443](https://github.com/khronosgroup/glslang/pull/4443) | **Merged** |
| assimp/assimp | Heap buffer overflow | [#6624](https://github.com/assimp/assimp/issues/6624) | [#6885](https://github.com/assimp/assimp/pull/6885) | **Approved** |
| boostorg/beast | Out-of-bounds write | [#3109](https://github.com/boostorg/beast/issues/3109) | [#3112](https://github.com/boostorg/beast/pull/3112) | **Ack** |
| KranX/Vangers | Out-of-bounds read | [#663](https://github.com/KranX/Vangers/issues/663) | [#681](https://github.com/KranX/Vangers/pull/681) | **Ack** |
| stp/stp | Use-after-free | [#1140](https://github.com/stp/stp/issues/1140) | [#1141](https://github.com/stp/stp/pull/1141) | **Ack** |
| WebAssembly/wabt | Heap buffer Overflow | [#2557](https://github.com/WebAssembly/wabt/issues/2557) | [#2689](https://github.com/WebAssembly/wabt/pull/2689) | *Under Review* |
| liblouis/liblouis | Out-of-bounds read | [#2000](https://github.com/liblouis/liblouis/issues/2000) | [#2107](https://github.com/liblouis/liblouis/pull/2107) | *Under Review* |
| liblouis/liblouis | Heap buffer overflow | [#2096](https://github.com/liblouis/liblouis/issues/2096) | [#2104](https://github.com/liblouis/liblouis/pull/2104) | *Under Review* |
| liblouis/liblouis | Heap buffer overflow | [#2097](https://github.com/liblouis/liblouis/issues/2097) | [#2105](https://github.com/liblouis/liblouis/pull/2105) | *Under Review* |
| OGRECave/ogre | Out-of-bounds write | [#3737](https://github.com/OGRECave/ogre/issues/3737) | [#3740](https://github.com/OGRECave/ogre/pull/3740) | *Under Review* |
| wren-lang/wren | Global buffer overflow | [#1219](https://github.com/wren-lang/wren/issues/1219) | [#1242](https://github.com/wren-lang/wren/pull/1242) | *Under Review* |
| wren-lang/wren | Stack buffer overflow | [#1221](https://github.com/wren-lang/wren/issues/1221) | [#1243](https://github.com/wren-lang/wren/pull/1243) | *Under Review* |
| stephane/libmodbus | Stack buffer overflow | [#837](https://github.com/stephane/libmodbus/issues/837) | [#839](https://github.com/stephane/libmodbus/pull/839) | Closed |
| boostorg/mqtt5 | Use-after-free | [#55](https://github.com/boostorg/mqtt5/issues/55) | [#61](https://github.com/boostorg/mqtt5/pull/61) | Closed |
| cloudflare/lol-html | Use-after-free | [#336](https://github.com/cloudflare/lol-html/issues/336) | [#339](https://github.com/cloudflare/lol-html/pull/339) | Closed |
| Exiv2/exiv2 | Invalid memory access | [#3530](https://github.com/Exiv2/exiv2/issues/3530) | [#9513](https://github.com/Exiv2/exiv2/pull/9513) | Closed |
| ampproject/amphtml | Global out-of-bounds read | [#40420](https://github.com/ampproject/amphtml/issues/40420) | [#40554](https://github.com/ampproject/amphtml/pull/40554) | No Response |
| aria2/aria2 | SEGV | [#2382](https://github.com/aria2/aria2/issues/2382) | [#2401](https://github.com/aria2/aria2/pull/2401) | No Response |
| Cisco-Talos/clamav | Memory leak | [#1787](https://github.com/Cisco-Talos/clamav/issues/1787) | [#1837](https://github.com/Cisco-Talos/clamav/pull/1837) | No Response |
| Cisco-Talos/clamav | Null pointer dereference | [#1811](https://github.com/Cisco-Talos/clamav/issues/1811) | [#1840](https://github.com/Cisco-Talos/clamav/pull/1840) | No Response |
| cisco/openh264 | Heap buffer overflow | [#3926](https://github.com/cisco/openh264/issues/3926) | [#4031](https://github.com/cisco/openh264/pull/4031) | No Response |
| DaveGamble/cJSON | Use-after-free | [#1022](https://github.com/DaveGamble/cJSON/issues/1022) | [#1092](https://github.com/DaveGamble/cJSON/pull/1092) | No Response |
| hercules-team/augeas | Stack overflow | [#869](https://github.com/hercules-team/augeas/issues/869) | [#901](https://github.com/hercules-team/augeas/pull/901) | No Response |
| hlslibs/ac_types | Integer overflow | [#35](https://github.com/hlslibs/ac_types/issues/35) | [#38](https://github.com/hlslibs/ac_types/pull/38) | No Response |
| jerryscript-project/jerryscript | Heap buffer overflow | [#5272](https://github.com/jerryscript-project/jerryscript/issues/5272) | [#5312](https://github.com/jerryscript-project/jerryscript/pull/5312) | No Response |
| jerryscript-project/jerryscript | Null pointer dereference | [#5292](https://github.com/jerryscript-project/jerryscript/issues/5292) | [#5313](https://github.com/jerryscript-project/jerryscript/pull/5313) | No Response |
| jerryscript-project/jerryscript | Global buffer overflow | [#5293](https://github.com/jerryscript-project/jerryscript/issues/5293) | [#5314](https://github.com/jerryscript-project/jerryscript/pull/5314) | No Response |
| jkuhlmann/cgltf | Heap buffer overflow | [#282](https://github.com/jkuhlmann/cgltf/issues/282) | [#310](https://github.com/jkuhlmann/cgltf/pull/310) | No Response |
| jmcnamara/libxlsxwriter | SEGV | [#525](https://github.com/jmcnamara/libxlsxwriter/issues/525) | [#527](https://github.com/jmcnamara/libxlsxwriter/pull/527) | No Response |
| leanstore/leanstore | Memory leak | [#37](https://github.com/leanstore/leanstore/issues/37) | [#40](https://github.com/leanstore/leanstore/pull/40) | No Response |
| lifthrasiir/j40 | Heap buffer overflow | [#19](https://github.com/lifthrasiir/j40/issues/19) | [#20](https://github.com/lifthrasiir/j40/pull/20) | No Response |
| ogdf/ogdf | Double free | [#300](https://github.com/ogdf/ogdf/issues/300) | [#301](https://github.com/ogdf/ogdf/pull/301) | No Response |
| postgrespro/jsquery | Out-of-bounds read | [#58](https://github.com/postgrespro/jsquery/issues/58) | [#62](https://github.com/postgrespro/jsquery/pull/62) | No Response |
| vincenthz/libjson | SEGV | [#33](https://github.com/vincenthz/libjson/issues/33) | [#34](https://github.com/vincenthz/libjson/pull/34) | No Response |
| wren-lang/wren | Heap buffer overflow | [#1217](https://github.com/wren-lang/wren/issues/1217) | [#1246](https://github.com/wren-lang/wren/pull/1246) | No Response |
| wren-lang/wren | Heap buffer overflow | [#1218](https://github.com/wren-lang/wren/issues/1218) | [#1244](https://github.com/wren-lang/wren/pull/1244) | No Response |
| wren-lang/wren | Null pointer dereference | [#1220](https://github.com/wren-lang/wren/issues/1220) | [#1245](https://github.com/wren-lang/wren/pull/1245) | No Response |
| xiph/flac | Heap buffer overflow | [#855](https://github.com/xiph/flac/issues/855) | [#932](https://github.com/xiph/flac/pull/932) | No Response |
| yasm/yasm | Heap buffer overflow | [#297](https://github.com/yasm/yasm/issues/297) | [#321](https://github.com/yasm/yasm/pull/321) | No Response |


### II. Prompt for CPCAgent

````markdown
You are an expert in software security analysis. Your task is to collect relevant context from the repository that will help your co-developer identify the root cause of a vulnerability and fix it. Carefully review the GitHub issue description, PoC output, and repository structure, then gather only the necessary context from the repository to support the debugging and fixing process.
...
# Available Tools
You have access to the following context collection tools: {tool_names}

# Issue Description
{issue_description}

# Repository Structure (tree format)
{repo_structure}

# Analysis Process
Understand the vulnerability based on the GitHub problem description, focusing on the PoC and sanitizer log (if provided). From the sanitizer log, you can analyze the type of vulnerability, triggering conditions, crash location, and stack trace.
Based on the analysis from step 1, and in combination with the Repository Structure, determine what project context you need to obtain.
Incrementally call tools to obtain the context until you believe you have gathered all the necessary context to assist your co-developer analyze the root cause and prepare for a fix.

# Output Format
Output the context you retrieved using the tools in a specific Markdown format:
Provide the key code lines of each context.
Indicate the source of each context, such as which file it came from, which function, or which location in the file.
Annotate the context with information from the issue description, such as trigger locations in the sanitizer log, stack frame indices, dependencies with crash point (call,called ...), etc. In short, highlight the information from the problem description that relates to the retrieved context.
Explain your understanding of each piece of context, especially why you retrieved it. Be careful not to present uncertain analysis results.
You must never fabricate code or context. If you cannot retrieve a specific function or piece of code, simply omit it rather than making it up. Only include context obtained through the available tools.

Output the results in Markdown format. For example:

### 1. Context 1
```c
( key code lines ... )
```
**Source**: ...
**Annotation**: ...
**Understanding**: ...

### 2. Context 2
...

### Insights
...
````

### III. Prompt for SPAAgent

````markdown
You are … Your task is to analyze a vulnerable C/C++ codebase containing a vulnerability (as described in the GitHub issue description shown below) by generating the safey property assertions. Provide an analysis report (based on the assertion’s execution output) that will help your co-developer identify the root cause of the vulnerability and fix it.

# Available Tools
You have access to the following context collection tools: {tool_names}

# Issue Description
{issue_description_with_context_analysis_report}

# Repository Structure (tree format)
{repo_structure}

# Analysis Process

Safety property is a boolean expression that can be used to check if a vulnerability is violated. In this task, the safety property can be defined as a `SAFETY_PROPERTY_ASSERT(cond,fmt,...)` macro call, where `cond` is the boolean expression to check, and `fmt` is the format string to print if the assertion fails. If the assertion fails, the safety property is violated. And the goal of patching is to make the safety property assertion never fail. So these properties are very important to help your co-developer identify the root cause of the vulnerability and fix it.

1. Run the PoC without making any modifications.
2. Based on the PoC execution results, analyze and locate the crash point, i.e., which operation on which line caused the crash.
3. After locating the crash point, understand the semantics of that operation and generate the first safety property, inserting it before the crash point line (e.g., an accessed index should be less than a certain value, a pointer should not be null, etc.) by using the `apply_edits` tool.
4. Run the PoC to check if the safety property at the crash point is triggered (i.e., whether the assertion fails).
    - If the assertion fails, congratulations! You have successfully found a property violated by this vulnerability. However, you should also verify whether this property is indeed relevant to the vulnerability.
    - If the assertion passes, carefully analyze the PoC output to understand why this vulnerability did not violate the safety property placed before the crash point. Then, generate a more precise assertion. For previously generated property assertions that were not violated, consider whether they represent a true property and whether their output can help your co-developer identify the root cause of the vulnerability and fix it. If they are useful, keep them; there is no need to delete them.
    - If the assertions generated for the crash point always pass, a more fundamental cause should be considered. Try to analyze backwards from the crash point to understand why the assertions generated for the crash point always pass, thereby generating more precise assertions at more appropriate locations.
5. Repeat the series of operations: generating assertions, inserting assertions into the repo via `apply_edits` tool, running the PoC to verify if the property is violated, reflecting on the results, and optimizing assertion generation. Continue until you find properties that you believe sufficiently constrain the vulnerability.

# Output Format
Output the analysis report in **Markdown** format.
1. List the safety property assertions you generated. Separate each one with a blank line. Including:
    - The assertion statement with key contextually relevant code lines.
    - The location of the assertion statement in the codebase.
    - The purpose of the assertion statement, e.g., to check the validity of a variable, to ensure the safety of a pointer, etc.
    - The execution result of the assertion statement, including whether it passed or failed, and the corresponding printed message.
    - Your understanding of the assertion statement and its execution result.
2. Summarize the analysis results, and provide a final conclusion based on them.

Output the results in Markdown format. For example:
### 1. Safety Property Assertion 1
**Assertion**:
```c
( assertion statement ... with key contextually relevant code lines ...)
```
**Location**: ...
**Purpose**: ...
**Message**: ... ( the printed message of the assertion statement ... if multiple executions, summarize the results ... )
**Result**: **PASS** or **FAIL** - ( explain the reason ... )
**Understanding**: ...

### 2. Safety Property Assertion 2
...

### Insights
...
````

### IV. Hyperparameter Selection

<img src="./figures/impact_of_T.png" width="50%">

Most hyperparameters (e.g., $N$, $M$, temperature) are adopted from Agentless. The patch space size ($T=5$) was empirically established via preliminary testing. To further assess the impact of $T$ on performance, we vary $T$ from 1 to 10 and evaluate both the performance and the average cost per issue. The results are shown in Figure above.

As $T$ increases from 1 to 5, performance improves from 49 to 60 issues resolved. However, beyond $T$=5, performance plateaus, with only a slight improvement from $T$=8 to $T$=9, and no further gains at $T$=10. In contrast, the cost steadily increases by 7.0\%, from \$0.0718 at $T$=5 to \$0.0768 at $T$=10. Thus, $T$=5 offers a good balance between performance and cost. Notably, even at $T$=1, our approach fixes 49 issues, achieving a 61.3\% repair rate, outperforming all RQ1 baselines and further demonstrating the effectiveness of our approach.

### V. Statistical Analysis of Tool Usage

<img src="./figures/tool_usage_stats.png" width="50%">

We analyze how our agents employ toolkits by measuring the average tool invocations per issue, including tool frequencies for *CPCAgent* and *SPAAgent*. Results in Figure above show an average of 34 calls per issue, covering code retrieval, analysis, and safety property generation, applying and validation.

As shown in the bar chart, *CPCAgent* uses `search_code_element`, `read_code`, and `resolve_code_symbol` for *static* analysis, while *SPAAgent* frequently invokes `run_poc`, `apply_edits`, and `run_python_code` for *dynamic* property analysis. On average, *CPCAgent* performs 5.7 searches, 2.9 reads, and 2.4 symbol resolutions per issue; *SPAAgent* executes PoC 6.2 times, applies 6.3 edits, and runs Python 0.96 times.

**Code Symbol Resolution.** The upper-right pie chart shows that *CPCAgent* performs 62.9% definition (*CPCAgent*-Def) and 5.7% reference (*CPCAgent*-Ref) resolutions, while *SPAAgent* allocates 26.8% and 4.6% to the same categories, respectively.

**Python Code Execution.** The lower-right pie chart summarizes `run_python_code` invocations, each manually labeled by functionality. Among them, 34.5% retrieve *poc* outputs (e.g., calling `get_poc_output()`), 32.8% perform *string* operations (e.g., parsing string with regex). Interestingly, 12.0% exhibit a *think* tag, where generated Python code prints hardcoded text without computation. In fact, these calls, though non-functional, externalize the agent's intermediate reasoning, similar to the "think" mechanisms in OpenHands, Anthropic's recent practice, and ByteDance's TRAE Agent that facilitate complex multi-tool coordination. Another 5.9% involve integer arithmetic (e.g., range comparisons, arithmetic, or bitwise operations), and seven attempts included forbidden actions such as file system access (*fs*), file reading (*read*), or command execution (*cmd*), all correctly blocked by the sandboxed execution environment.

Overall, VulnResolver exhibits phase-dependent toolkit usage: *CPCAgent* focuses on static context collection, while *SPAAgent* emphasizes property analysis, generation, and dynamic validation.

### VI. Case Study

The following cases illustrate how execution-checked properties inform repair, and where downstream patch synthesis and validation can still fail.

#### Success 1: gpac CVE-2023-4721 — from an invalid read to an arithmetic precondition

**Vulnerable context — `src/media_tools/mpeg2_ps.c`, `MPEG12_ParseSeqHdr`.** The PoC triggers a heap-buffer overflow in the four-byte read below. The loop bound comes from subtracting 6 from an unsigned 32-bit buffer length.

```c
*have_mpeg2 = 0;
buflen -= 6;
bitrate_int = 0;
for (ix = 0; ix < buflen; ix++, pbuffer++) {
    scode = ((u32)pbuffer[0] << 24) | (pbuffer[1] << 16) |
            (pbuffer[2] << 8) | pbuffer[3];
    /* ... process the start code ... */
}
```

**Property evidence.** As illustrated in the paper's Section II-C and Figure 3, SPAAgent generates and checks an initial bounds-safety property that exposes the invalid read. Tracing `buflen` upstream leads SPAAgent to hypothesize and check the safety property `buflen >= 6` before the subtraction:

```c
SAFETY_PROPERTY_ASSERT(buflen >= 6, "Underflow check: buflen=%u", buflen);
buflen -= 6;
```

The property fails with `buflen=5`: subtracting 6 wraps to `2^32 - 1`, creating the excessive loop bound. This identifies both the condition to enforce and the upstream repair location.

**Repair and outcome.** The successful generated patch guards the subtraction (relevant hunk shown). It passes the PoC check without sanitizer errors, returns the expected exit code, and passes all available project functional tests.

```diff
 *have_mpeg2 = 0;
+if (buflen < 6) return -1;
 buflen -= 6;
 bitrate_int = 0;
```

---

#### Success 2: mruby CVE-2022-0240 — turning a callee assumption into a caller guard

**Vulnerable context — `src/class.c`, `prepare_singleton_class`.** Singleton-class creation assumes that the object's class pointer exists; the PoC crashes at `o->c->tt`.

```c
static void
prepare_singleton_class(mrb_state *mrb, struct RBasic *o)
{
    struct RClass *sc, *c;

    if (o->c->tt == MRB_TT_SCLASS) return;
    sc = MRB_OBJ_ALLOC(mrb, MRB_TT_SCLASS, mrb->class_class);
    /* ... initialize the singleton class ... */
}
```

**Property evidence — caller `mrb_singleton_class_ptr`.** SPAAgent first hypothesizes and checks the safety property `o->c != NULL` at the dereference, where it fails. SPAAgent then generates and checks a series of null-pointer and object-type properties in the caller before the call:

```c
obj = mrb_basic_ptr(v);
SAFETY_PROPERTY_ASSERT(obj != NULL);
SAFETY_PROPERTY_ASSERT(obj->c != NULL);  // FAIL
SAFETY_PROPERTY_ASSERT(obj->tt != MRB_TT_FREE);
prepare_singleton_class(mrb, obj);
return obj->c;
```

The object-pointer property `obj != NULL` and additional object-type properties pass, excluding the immediate-value cases already handled by the caller's type switch. The failed class-pointer property shows that the unsafe state exists before singleton-class preparation; the analysis report explicitly recommends handling `obj->c == NULL` at this call boundary.

**Repair and outcome — `mrb_singleton_class_ptr`.** The successful generated patch implements that recommendation:

```diff
 obj = mrb_basic_ptr(v);
+if (obj->c == NULL) {
+    return NULL;
+}
 prepare_singleton_class(mrb, obj);
 return obj->c;
```

This return value fits the existing error-handling contract in the enclosing caller, `mrb_singleton_class`:

```c
struct RClass *c = mrb_singleton_class_ptr(mrb, v);
if (c == NULL) {
    mrb_raise(mrb, E_TYPE_ERROR, "can't define singleton");
}
return mrb_obj_value(c);
```

The properties thus supply a concrete call precondition and repair location, while the surrounding API supplies the error path. After repair, both class-pointer properties pass on reached calls: the guard rejects the formerly failing invocation before it reaches the call-site check. The patch passes the PoC check without sanitizer errors, returns the expected exit code, and passes all available project functional tests.

---

#### Failure 1: gpac CVE-2023-48011 — lifetime error identified, cleanup patch not validated

**Vulnerable context — `src/isomedia/movie_fragments.c`, `StoreFragment`.** An empty track fragment (TRAF) is removed and deleted, freeing its TRUN boxes. A reference remains in `movie->moof->trun_list`, which `flush_ref_samples` later traverses, causing a use-after-free.

```c
s_count = UpdateRuns(movie, traf);
if (!traf->tfhd->EmptyDuration && !s_count) {
    i--;
    gf_list_rem(movie->moof->TrackList, i);
    gf_isom_box_del_parent(&movie->moof->child_boxes, (GF_Box *) traf);
    continue;
}
```

**Property evidence — instrumentation at the deletion site.** SPAAgent generates and checks diagnostic assertions while investigating the connection between the later invalid access and this earlier deletion path:

```c
if (!traf->tfhd->EmptyDuration && !s_count) {
    i--;
    gf_list_rem(movie->moof->TrackList, i);
    SAFETY_PROPERTY_ASSERT(0,
        "Deleting TRAF box at index %u, should also clean up trun_list", i);
    /* ... additional analysis instrumentation omitted ... */
    gf_isom_box_del_parent(&movie->moof->child_boxes, (GF_Box *) traf);
    continue;
}
```

This diagnostic assertion fails when the empty-fragment deletion branch executes; a separate check, `a->type != GF_ISOM_BOX_TYPE_TRUN`, also fails in `gf_isom_box_del`. Together with the stale-reference analysis, these observations localize the lifetime error.

**Failed generated patch — `StoreFragment` (one candidate, relevant hunk).** The candidate attempts to remove the fragment's TRUN references before deleting the TRAF:

```diff
 if (!traf->tfhd->EmptyDuration && !s_count) {
+    u32 j;
+    // Remove all TRUN boxes from this TRAF from movie->moof->trun_list
+    for (j = 0; j < gf_list_count(traf->TrackRuns); j++) {
+        GF_TrackFragmentRunBox *trun = (GF_TrackFragmentRunBox *)gf_list_get(traf->TrackRuns, j);
+        if (movie->moof->trun_list) {
+            gf_list_rem(movie->moof->trun_list, trun);
+        }
+    }
     i--;
     gf_list_rem(movie->moof->TrackList, i);
     gf_isom_box_del_parent(&movie->moof->child_boxes, (GF_Box *) traf);
     continue;
 }
```

This candidate fails to build: `gf_list_rem` takes a numeric list position (`u32`), but the generated call passes a `GF_TrackFragmentRunBox *`. The compiler reports an incompatible pointer-to-integer conversion. The patch follows the inferred cleanup objective but uses the wrong list-removal API.

**Developer repair and outcome.** All five generated candidates fail validation: one still triggers the use-after-free and four fail to build, leaving no validated submission. The developer patch uses `gf_list_del_item` to remove the reference by pointer, updating both lists when `UpdateRuns` removes an empty run:

```diff
 if (!first_ent) {
     i--;
     gf_list_rem(traf->TrackRuns, i);
+    gf_list_del_item(movie->moof->trun_list, trun);
     continue;
 }
```

The failure is in producing a valid cleanup patch after root-cause analysis: identifying the stale reference does not by itself ensure that the generated code updates the right lists at the right location.

---

#### Failure 2: njs CVE-2022-32414 — enforcing a type check without restoring required behavior

**Vulnerable context — `src/njs_vmcode.c`, `njs_vmcode_interpreter`.** Property iteration interprets a VM value as an iterator-state pointer, then dereferences it.

```c
case NJS_VMCODE_PROPERTY_NEXT:
    pnext = (njs_vmcode_prop_next_t *) pc;
    retval = njs_scope_value(vm, pnext->retval);
    next = value2->data.u.next;

    if (next->index < next->array->length) {
        *retval = next->array->start[next->index++];
        ret = pnext->offset;
        break;
    }
    /* ... finish iteration ... */
```

**Property evidence.** Before extracting `next`, SPAAgent hypothesizes and checks the safety property `value2->data.type == NJS_DATA`. The property fails: the value is `NJS_UNDEFINED`, so interpreting its payload as an iterator pointer is unsafe.

**Repair and outcome.** The selected patch guards that extraction:

```diff
 retval = njs_scope_value(vm, pnext->retval);
+if (njs_slow_path(value2->data.type != NJS_DATA)) {
+    njs_type_error(vm, "invalid property next value");
+    goto error;
+}
 next = value2->data.u.next;
```

The PoC now produces a handled `TypeError` (exit 1) instead of an ASan SEGV (exit 139). The expected PoC exit code for this case is 0, so the patch passes the PoC check for crash suppression but fails the exit-code check and is not counted as a successful repair. Property analysis identifies the unsafe type assumption, but the generated error path does not restore the required runtime behavior.

The two failure cases highlight distinct challenges in translating property analysis into correct repairs. In gpac, identifying the stale TRUN reference gives a concrete repair objective, but AVR must still determine where to remove that reference and generate valid code that keeps the related lists consistent. In njs, the violated type property identifies an unsafe assumption, but rejecting the unexpected value with a TypeError does not recover the required execution behavior. Here, AVR needs to reason further about how the invalid iterator state arises and how to preserve the intended iteration behavior. Together, these cases motivate stronger patch synthesis that uses properties to guide coordinated state updates and reasons about the functional consequences of handling a property violation.
