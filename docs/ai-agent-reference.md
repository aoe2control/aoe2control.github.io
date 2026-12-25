# AI coding assistants

Give your coding assistant both files. The **reference** lists Lua functions, types and enums. The **instructions** explain how to use them in a CONTROL module.

!!! tip "Engine reference"
    <a href="../assets/CONTROL_LUA_ENGINE_REFERENCE.md.raw" class="md-button md-button--primary" download="CONTROL_LUA_ENGINE_REFERENCE.md">Download reference</a>

    <button class="md-button md-button--primary" id="copy-reference-btn" onclick="window.copyAgentReference()">
        <span class="copy-btn-text">Copy reference</span>
    </button>

    <script>
    (function() {
      window.copyAgentReference = async function() {
        const btn = document.getElementById('copy-reference-btn');
        const textEl = btn ? btn.querySelector('.copy-btn-text') : null;
        try {
          const assetUrl = new URL('../assets/CONTROL_LUA_ENGINE_REFERENCE.md.raw', window.location.href).href;
          const r = await fetch(assetUrl);
          if (!r.ok) throw new Error('Fetch failed');
          const text = await r.text();
          await navigator.clipboard.writeText(text);
          if (textEl) { textEl.textContent = 'Copied!'; setTimeout(function() { textEl.textContent = 'Copy reference'; }, 2000); }
        } catch (e) {
          if (textEl) textEl.textContent = 'Copy failed — use download instead';
        }
      };
    })();
    </script>

!!! tip "Agent instructions"
    <a href="../assets/CONTROL_LUA_AGENT_INSTRUCTIONS.md.raw" class="md-button md-button--primary" download="CONTROL_LUA_AGENT_INSTRUCTIONS.md">Download instructions</a>

    <button class="md-button md-button--primary" id="copy-instructions-btn" onclick="window.copyAgentInstructions()">
        <span class="copy-btn-text">Copy instructions</span>
    </button>

    <script>
    (function() {
      window.copyAgentInstructions = async function() {
        const btn = document.getElementById('copy-instructions-btn');
        const textEl = btn ? btn.querySelector('.copy-btn-text') : null;
        try {
          const assetUrl = new URL('../assets/CONTROL_LUA_AGENT_INSTRUCTIONS.md.raw', window.location.href).href;
          const r = await fetch(assetUrl);
          if (!r.ok) throw new Error('Fetch failed');
          const text = await r.text();
          await navigator.clipboard.writeText(text);
          if (textEl) { textEl.textContent = 'Copied!'; setTimeout(function() { textEl.textContent = 'Copy instructions'; }, 2000); }
        } catch (e) {
          if (textEl) textEl.textContent = 'Copy failed — use download instead';
        }
      };
    })();
    </script>

## How to use them

1. Save both files in your Lua project's root folder.
2. In your assistant's project instructions, tell it to follow `CONTROL_LUA_AGENT_INSTRUCTIONS.md` and look up names in `CONTROL_LUA_ENGINE_REFERENCE.md`.

For a chat assistant, paste both files before describing your module. Refresh both after each CONTROL update.
