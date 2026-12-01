<script lang="ts">
    import { goto } from "$app/navigation";
    
    function onclick(){
        let room = prompt("Room id:");
        if(room) goto(`/room/${room}`);
    }
</script>
<h1>mahjong</h1>
<button {onclick}>join room</button>
<h2>see also</h2>
<a href="https://empire.madum.cc">empire: real time risk</a>
