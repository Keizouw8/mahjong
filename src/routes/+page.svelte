<script lang="ts">
    import { goto } from "$app/navigation";
</script>
<h1>mahjong</h1>
<button onclick={_ => goto(`/room/${prompt("Room id:")}`)}>join room</button>
<h2>see also</h2>
<a href="https://empire.madum.cc">empire: real time risk</a>