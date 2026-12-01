<!-- markdownlint-disable -->

# Hardening Report: Timmyy3000--enkii/v1.5.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Timmyy3000--enkii/v1.5.0** was hardened automatically. 5 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) broken: the 'Mask OpenRouter API key' step puts a ${{ }} expression straight into its run: script: `run: echo "::add-mask::${{ inputs.openrouter_api_key }}"`. The value is pasted into the script before the shell parses it, so shell metacharacters in the input can run commands. Fix: pass the value in through env: (e.g. OPENROUTER_API_KEY: ${{ inputs.openrouter_api_key }}) and use `echo "::add-mask::$OPENROUTER_API_KEY"`.

Locations:

- `action.yml:107`

### script-injection (severity: high)

Rule (a) broken: the 'Mask Anthropic API key' step puts a ${{ }} expression straight into its run: script: `run: echo "::add-mask::${{ inputs.anthropic_api_key }}"`. The value is pasted into the script before the shell parses it, so shell metacharacters in the input can run commands. Fix: pass the value in through env: and use the quoted "$ANTHROPIC_API_KEY".

Locations:

- `action.yml:112`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.openrouter_api_key }}" appears directly in run: block of step "Mask OpenRouter API key"; move to env: map

Locations:

- `action.yml:108`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.anthropic_api_key }}" appears directly in run: block of step "Mask Anthropic API key"; move to env: map

Locations:

- `action.yml:113`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index b1692d2..b64f3d9 100644
--- a/action.yml
+++ b/action.yml
@@ -101,18 +101,39 @@ outputs:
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
 
@@ -159,7 +180,7 @@ runs:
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

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

In action.yml, the 'Mask OpenRouter API key' and 'Mask Anthropic API key' steps no longer paste the input expressions straight into their run: scripts. Each key now comes in through the step's env: block (OPENROUTER_API_KEY / ANTHROPIC_API_KEY) and is used as a quoted shell variable in the echo "::add-mask::..." command. This puts back the previous harden's change. The other uses: lines were already pinned to commit SHAs. I haven't run the action to test it.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In action.yml, the 'Prepare enkii diagnostics' step now strips newlines and carriage returns from diagnostics_dir before writing ENKII_DIAGNOSTICS_DIR to $GITHUB_ENV. The mktemp call stays a separate assignment, so the step still stops on failure as before.

