<script lang="ts">
	import { onMount } from "svelte";
	import { page } from "$app/state";
	import { goto } from "$app/navigation";
	
	import PartySocket from "partysocket";
	import Game, { type SGame } from "../../../../shared/game";
	import type Tile from "../../../../shared/tiles";

	import { fetchTTS, localTTS } from "$lib";

	import SettingsElement from "./settings.svelte";
	import Hand from "./hand.svelte";
	import TileElement from "./tile.svelte";

	const tileBack = "\u{1F02B}";

	// svelte-ignore non_reactive_update
	let socket: PartySocket;
	let roomid = $derived(page.params.id);
	let uuid = $state("");
	let users: { [key: string]: User } = $state({});
	let game: Game | false = $state(false);

	let settingsPage = $state(false);
	let settings: Settings = $state({
		audio: {
			english: false,
			discarded: true,
			local: true,
			dingTurn: false
		},
		spectators: {
			hide: false,
			last: true
		}
	});
	
	let previous: Tile | undefined = undefined;
	let current: Tile | undefined = $derived(game ? (game as Game).current : undefined);
	let hand: Tile[] = $state([]);
	let open: Tile[] = $state([]);

	let players = $derived(Object.values(users)
		.sort((a, b) =>settings.spectators.last ? +b.playing - +a.playing : 0)
		.filter(user => settings.spectators.hide ? user.playing || user.id == uuid : true));
	let startable = $derived(!Object.values(users).filter(user => user.playing).length);

	let events: { [key: string]: Function } = {
		uuid(id: string){ uuid = id; },
		users(p: { [key: string]: User }){ users = p; },
		game(g: SGame | false){
			game = g && Game.import(g);
			if(game && game.players[uuid]){
				hand = game.players[uuid].hand.tiles;
				open = game.players[uuid].open.tiles;
			}
		},
		previousPlayerDiscarded(){
			if (!settings.audio.dingTurn) return;
			let audio = new AudioContext();
			
			let gain = audio.createGain();
			gain.gain.value = 0.33;
			gain.connect(audio.destination);
			
			let oscillator = audio.createOscillator();
			oscillator.type = "sine";
			oscillator.frequency.value = 600;
			oscillator.connect(gain);
			oscillator.start();
			
			setTimeout(() => oscillator.stop(), 400);
		}
	};

	onMount(function(){
		socket = new PartySocket({
			host: import.meta.env.DEV ? `${window.location.hostname}:1999` : window.location.host,
			room: roomid
		});

		socket.onclose = () => goto("/");
		socket.onmessage = function({ data }){
			let { event, payload }: Message = JSON.parse(data);
			events[event]?.(payload);
		}
		
		return () => socket.close();
	});

	function send(event: string, payload?: any){
		socket.send(JSON.stringify({ event, payload }));
	}

	$effect(function(){
		window.speechSynthesis.cancel();	
		if(!current) return;
		if(current.id != previous?.id && settings.audio.discarded){
			if (settings.audio.local) localTTS(current, settings.audio.english);
			else fetchTTS(current, settings.audio.english);
		}
		previous = current;
	});
</script>

<a href="/">home</a>
<button onclick={() => settingsPage = !settingsPage}>{ settingsPage ? "close" : "open" } settings</button>
{#if settingsPage}
	<SettingsElement bind:value={settings} />
{/if}
<h1>room: {roomid}</h1>
<h2>game</h2>
{#if game}
	<button onclick={() => send("endGame")}>end game</button>
	<h4>deck <button onclick={() => send("drawTile")}>draw</button></h4>
	<span>{game.deck.size()} tiles</span>
	<h4>current tile <button disabled={!game.current} onclick={() => send("drawTile", true)}>draw</button></h4>
	{#if current}
		<TileElement tile={current} size={75} />
	{:else}
		<span>empty</span>
	{/if}
	<h4>discard pile</h4>
	<Hand tiles={(game as Game).pile.tiles} />
{:else}
	<button onclick={() => send("startGame")} disabled={startable}>start game</button>
{/if}

<h2>users</h2>
{#each players as user (user.id)}
	<div style="color: {user.playing ? "unset" : "gray"}">
		{#if user.id == uuid}
			<b>
				<span role="textbox" tabindex="0" bind:innerText={user.username} contenteditable
					onblur={_ => send("updateUser", { username: user.username.replaceAll(/\s/g, "") })}
					onkeydown={function (e) {
						if (e.key == "Enter" || e.key == "Escape") {
							e.preventDefault();
							e.currentTarget.blur();
						}
					}}></span>
				(you)
			</b>
		{:else}
			<b>{user.username}</b>
		{/if}
		<ul>
			<li>Points: {user.points}
				{#if user.id == uuid}
					<button onclick={_ => send("add", parseFloat(prompt("How many points?") || "0") || 0)}>add</button>
				{:else}
					<button onclick={_ => send("pay", { recipient: user.id, amount: parseFloat(prompt("How many points?") || "0") || 0 })}>pay</button>
				{/if}
			</li>
			{#if game && user.playing}
				<li>Open:
					{#if user.id == uuid && open}
						<Hand interactive tiles={open} size={75} {socket}
							sortEvent="sortOpen"
							onClick={tile => _ => send("closeTile", tile.id)} />
					{:else}
						<Hand tiles={game.players[user.id].open.tiles} />
					{/if}
				</li>
				<li>Hand:
					{#if user.id == uuid && hand}
						<Hand interactive tiles={hand} size={75} {socket}
							sortEvent="sortHand"
							onClick={tile => _ => send("openTile", tile.id)}
							onContext={tile => e => {
								e.preventDefault();
								send("discardTile", tile.id);
							}} />
					{:else}
						<span style="font-size: 50px;">{tileBack.repeat(game.players[user.id].hand.size())}</span>
					{/if}
				</li>
			{:else}
				<li>Stance:
					{ ["spectator", "player"][+user.playing] }
					{#if user.id == uuid && !game}
						<button onclick={_ => send("updateUser", { playing: !user.playing })}>toggle</button>
					{/if}
				</li>
			{/if}
		</ul>
	</div>
{/each}