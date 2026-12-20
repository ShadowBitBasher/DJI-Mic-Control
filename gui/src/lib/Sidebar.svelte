<script>
  import DevicePicto from "./DevicePicto.svelte";
  import BatteryIcon from "./BatteryIcon.svelte";

  // `expanded` false = a slim rail of device pictures (the default);
  // true = the full list with names, serials and batteries.
  let { devices = [], selected = null, onselect, expanded = true, ontoggle } = $props();
</script>

<aside
  class="sidebar"
  class:rail={!expanded}
  onclick={(e) => {
    /* Clicking anywhere that isn't a device row or the toggle (the header,
       gaps between rows, or empty space below the list) deselects the
       current device. */
    if (!e.target.closest(".device, .toggle")) onselect?.(null);
  }}
>
  <div class="sidebar-head">{expanded ? "Devices" : ""}</div>

  {#if devices.length === 0}
    <div class="empty">{expanded ? "No devices" : ""}</div>
  {:else}
    <ul class="device-list">
      {#each devices as d (d.id)}
        <li>
          <button
            class="device"
            class:active={d.id === selected}
            onclick={() => onselect?.(d.id)}
            title={expanded ? undefined : `${d.model_name} · ${d.connected ? "Connected" : "Connecting…"}`}
            aria-label={expanded ? undefined : d.model_name}
          >
            <span class="picto-wrap">
              <DevicePicto pictogram={`${d.pictogram_key}-rx`} size={40} />
              {#if !expanded}
                <span class="dot rail-dot" class:connected={d.connected}></span>
              {/if}
            </span>
            <span class="labels">
              <span class="name">{d.model_name}</span>
              <span class="serial">{d.rx_serial ?? d.id}</span>
              {#if d.tx?.some((t) => t)}
                <span class="tx-batteries">
                  {#each d.tx as tx, i}
                    {#if tx}
                      <span class="tx-battery">
                        <span class="tx-battery-label">TX{i + 1}</span>
                        <BatteryIcon value={tx.battery} charging={!!tx.charging} size={16} />
                      </span>
                    {/if}
                  {/each}
                </span>
              {/if}
            </span>
            <span
              class="dot"
              class:connected={d.connected}
              title={d.connected ? "Connected" : "Connecting…"}
            ></span>
          </button>
        </li>
      {/each}
    </ul>
  {/if}

  <button
    class="toggle"
    onclick={ontoggle}
    aria-label={expanded ? "Collapse device bar" : "Expand device bar"}
    aria-expanded={expanded}
    title={expanded ? "Collapse" : "Expand"}
  >
    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
      <rect x="3.5" y="4.5" width="17" height="15" rx="2.5" />
      <path d="M9 4.5v15" />
      <path d={expanded ? "M15.5 10l-2 2 2 2" : "M13.5 10l2 2-2 2"} />
    </svg>
    {#if expanded}<span>Collapse</span>{/if}
  </button>
</aside>

<style>
  .sidebar {
    width: 260px;
    min-height: 0;
    height: 100%;
    background: var(--bg-panel);
    display: flex;
    flex-direction: column;
    overflow-y: auto;
  }
  /* Rail: just the pictures, centered in the 64px bar. */
  .rail .device-list {
    padding: 6px 10px;
    align-items: flex-start;
  }
  .rail .device {
    width: 44px;
    padding: 1px;
    justify-content: center;
  }
  .rail .labels,
  .rail .device > .dot {
    display: none;
  }
  .picto-wrap {
    position: relative;
  }
  .rail-dot {
    position: absolute;
    right: -2px;
    bottom: 1px;
    width: 10px;
    height: 10px;
    border: 2px solid var(--bg-panel);
    box-sizing: content-box;
  }
  .rail-dot.connected {
    box-shadow: none;
  }
  .toggle {
    margin-top: auto;
    align-self: flex-start;
    display: flex;
    align-items: center;
    gap: 8px;
    margin-left: 10px;
    margin-bottom: 10px;
    height: 32px;
    min-width: 44px;
    padding: 0 12px;
    justify-content: center;
    border: 1px solid transparent;
    border-radius: var(--radius-sm);
    background: transparent;
    color: var(--text-dim);
    font-size: 12.5px;
    font-weight: 500;
    white-space: nowrap;
  }
  .rail .toggle {
    padding: 0;
  }
  .toggle:hover {
    background: var(--bg-elev);
    color: var(--text);
  }
  .toggle svg {
    display: block;
    flex: 0 0 auto;
  }
  .device:focus-visible,
  .toggle:focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 2px;
  }
  .sidebar-head {
    padding: 16px 16px 8px;
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--text-faint);
  }
  .empty {
    padding: 12px 16px;
    color: var(--text-faint);
  }
  .device-list {
    list-style: none;
    margin: 0;
    padding: 6px 10px;
    display: flex;
    flex-direction: column;
    gap: 5px;
  }
  .device {
    width: 100%;
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 10px 12px;
    border: 1px solid transparent;
    border-radius: var(--radius-sm);
    background: transparent;
    color: var(--text);
    text-align: left;
    transition: background 0.12s, border-color 0.12s;
  }
  .device:hover {
    background: var(--bg-elev);
  }
  .device.active {
    background: var(--accent-soft);
    border-color: color-mix(in srgb, var(--accent) 40%, transparent);
  }
  .picto-wrap {
    flex: 0 0 40px;
    height: 40px;
    display: grid;
    place-items: center;
  }
  .labels {
    flex: 1 1 auto;
    min-width: 0;
    display: flex;
    flex-direction: column;
    line-height: 1.3;
  }
  .name {
    font-weight: 600;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  .serial {
    font-size: 12px;
    color: var(--text-dim);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  .tx-batteries {
    display: flex;
    gap: 12px;
    margin-top: 4px;
  }
  .tx-battery {
    display: inline-flex;
    align-items: center;
    gap: 5px;
  }
  .tx-battery-label {
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 0.04em;
    color: var(--text-faint);
  }
  .dot {
    flex: 0 0 auto;
    width: 9px;
    height: 9px;
    border-radius: 50%;
    background: var(--text-faint);
  }
  .dot.connected {
    background: var(--good);
    box-shadow: 0 0 0 3px color-mix(in srgb, var(--good) 22%, transparent);
  }
</style>
