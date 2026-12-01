<!-- markdownlint-disable -->

# Hardening Report: Timmyy3000--enkii/v1.4.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Timmyy3000--enkii/v1.4.1** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Mask OpenRouter API key' step puts an expression straight into the run: script: `run: echo "::add-mask::${{ inputs.openrouter_api_key }}"`. The input value is substituted into the bash script before the shell runs, so shell metacharacters in it would execute. Fix: pass the input through an env: variable (e.g. OPENROUTER_API_KEY) and run `echo "::add-mask::$OPENROUTER_API_KEY"`.

Locations:

- `action.yml:99`

### script-injection (severity: high)

Rule (a): the 'Mask Anthropic API key' step puts an expression straight into the run: script: `run: echo "::add-mask::${{ inputs.anthropic_api_key }}"`. The input value is substituted into the bash script before the shell runs. Fix: pass it through an env: variable and use a double-quoted "$ANTHROPIC_API_KEY".

Locations:

- `action.yml:104`

### github-env-injection (severity: high)

The 'Prepare enkii diagnostics' step writes `echo "ENKII_DIAGNOSTICS_DIR=$diagnostics_dir" >> "$GITHUB_ENV"` with no `printf '%s' ... | tr -d '\n\r'` step first. diagnostics_dir is built by mktemp from inherited process env vars (RUNNER_TEMP, GITHUB_RUN_ID, GITHUB_RUN_ATTEMPT) that this script reads rather than sets. A composite action inherits its env from the calling workflow, so the check treats these as untrusted. The real risk is low because the runner sets these values, but the strict rule requires the newline strip. Fix: safe=$(printf '%s' "$diagnostics_dir" | tr -d '\n\r') and write "ENKII_DIAGNOSTICS_DIR=$safe".

Locations:

- `action.yml:122`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.openrouter_api_key }}" appears directly in run: block of step "Mask OpenRouter API key"; move to env: map

Locations:

- `action.yml:100`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.anthropic_api_key }}" appears directly in run: block of step "Mask Anthropic API key"; move to env: map

Locations:

- `action.yml:105`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 0a2b474..f39928c 100644
--- a/action.yml
+++ b/action.yml
@@ -93,18 +93,39 @@ outputs:
 runs:
   using: "composite"
   steps:
     - name: Mask OpenRouter API key
       if: ${{ inputs.openrouter_api_key != '' }}
       shell: bash
-      run: echo "::add-mask::${{ inputs.openrouter_api_key }}"
+      env:
+        OPENROUTER_API_KEY: ${{ inputs.openrouter_api_key }}
+      run: echo "::add-mask::$OPENROUTER_API_KEY"
 
     - name: Mask Anthropic API key
       if: ${{ inputs.anthropic_api_key != '' }}
       shell: bash
-      run: echo "::add-mask::${{ inputs.anthropic_api_key }}"
+      env:
+        ANTHROPIC_API_KEY: ${{ inputs.anthropic_api_key }}
+      run: echo "::add-mask::$ANTHROPIC_API_KEY"
 
     - name: Setup Bun
       uses: oven-sh/setup-bun@0c5077e51419868618aeaa5fe8019c62421857d6 # v2
       with:
         bun-version: 1.2.11
 
@@ -149,7 +170,7 @@ runs:
     - name: Upload enkii diagnostics
       if: ${{ always() && inputs.diagnostics != 'false' && steps.enkii.outputs.diagnostics_path != '' }}
       continue-on-error: true
       uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02 # v4.6.2
       with:
         name: ${{ steps.enkii.outputs.diagnostics_name }}
         path: ${{ steps.enkii.outputs.diagnostics_path }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, github-env-injection, prior-fix

**Notes:**

action.yml: the two mask steps now pass the API keys in through env vars (OPENROUTER_API_KEY, ANTHROPIC_API_KEY) and reference them as "$VAR". This puts back the previous harden's patch. In the diagnostics step, newlines and carriage returns are now stripped from the mktemp output before it is written to $GITHUB_ENV. The mktemp assignment is still its own line, so errexit still stops the step if mktemp fails.

