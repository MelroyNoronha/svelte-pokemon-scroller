<script lang="ts">
    import { onMount } from "svelte";

    interface Pokemon {
        name: string;
        url: string;
    }

    interface PokemonResponse {
        results: Pokemon[];
        next: string | null;
        previous: string | null;
        count: number;
    }

    interface PokemonDetailsResponse {
        abilities: { ability: { name: string } }[];
        name: string;
        height: number;
        weight: number;
        sprites: { front_default: string };
    }

    let pokemons: Pokemon[] = $state([]);
    let pokemonDetails: PokemonDetailsResponse | undefined = $state();
    const LIMIT = 40;
    let url: string | null = $state(
        `https://pokeapi.co/api/v2/pokemon/?offset=0&limit=${LIMIT}`,
    );
    let hasMore = $state(false);
    let sentinel: HTMLDivElement | undefined = $state();
    let loading = $state(false);
    let error: string | null = $state(null);

    let loadingDetailsUrl: string | null = $state(null);
    let loadingDetails = $state(false);
    let detailsError: string | null = $state(null);

    const fetchPokemonList = async () => {
        if (loading || !url) return;

        loading = true;
        error = null;

        try {
            // API doc: https://pokeapi.co/v2/openapi/operations/pokemon_list
            const response = await fetch(url);

            if (!response.ok) {
                throw new Error("pokemon fetch failed");
            }

            const data: PokemonResponse = await response.json();
            pokemons = [...pokemons, ...data.results];
            hasMore = !!data.next;
            url = data?.next;
        } catch {
            error = "Couldn't catch em all :/";
        } finally {
            loading = false;
        }
    };

    const fetchPokemonDetails = async (url: string | null) => {
        if (loadingDetails || !url) return;

        loadingDetails = true;
        loadingDetailsUrl = url;
        detailsError = null;
        pokemonDetails = undefined;

        try {
            const response = await fetch(url);
            const data: PokemonDetailsResponse = await response.json();
            pokemonDetails = data;
        } catch {
            detailsError = "Could not get details for your pokemon.";
        } finally {
            loadingDetails = false;
        }
    };

    onMount(() => {
        fetchPokemonList();
    });

    $effect(() => {
        if (!hasMore || !sentinel) return;

        const observer = new IntersectionObserver(
            (entries) => {
                if (entries[0].isIntersecting) {
                    fetchPokemonList();
                }
            },
            {
                root: null,
                rootMargin: "0px 0px 400px 0px",
                threshold: 1,
            },
        );

        observer.observe(sentinel);

        return () => observer.disconnect();
    });
</script>

<h1 class="header">Gotta catch em all!</h1>
<div>
    {#each pokemons as pokemon (pokemon.name)}
        <div class="card">
            <p class="pokemon-name regular-text">
                {pokemon.name}
            </p>

            {#if loadingDetailsUrl !== pokemon.url}
                <button onclick={() => fetchPokemonDetails(pokemon.url)}>
                    Show more!
                </button>
            {/if}

            {#if loadingDetailsUrl === pokemon.url}
                <div class="card-details">
                    {#if loadingDetails}
                        <p class="regular-text">
                            loading {pokemon.name}...
                        </p>
                    {/if}

                    {#if detailsError}
                        <p class="regular-text">
                            {detailsError}
                            <button
                                onclick={() =>
                                    fetchPokemonDetails(loadingDetailsUrl)}
                            >
                                Try again.
                            </button>
                        </p>
                    {/if}

                    {#if pokemonDetails !== undefined}
                        <img
                            src={pokemonDetails?.sprites.front_default}
                            alt={`image of ${pokemonDetails.name}`}
                        />
                        <div class="detail-column">
                            <p class="small-text">
                                <strong>
                                    Height: {pokemonDetails?.height}
                                </strong>
                            </p>
                            <p class="small-text">
                                <strong>
                                    Weight: {pokemonDetails?.weight}
                                </strong>
                            </p>
                            <p class="small-text">
                                <strong>
                                    Abilities: {pokemonDetails?.abilities
                                        .map((item) => item.ability.name)
                                        .join(",")}
                                </strong>
                            </p>
                        </div>
                    {/if}
                </div>
            {/if}
        </div>
    {/each}
</div>

{#if loading}
    <p class="regular-text">catching more...</p>
{/if}

{#if error}
    <p class="regular-text">
        {error} <button onclick={fetchPokemonList}>Try again.</button>
    </p>
{/if}

{#if hasMore && pokemons.length > 0}
    <div bind:this={sentinel}></div>
{/if}

{#if !hasMore && pokemons.length > 0}
    <p class="regular-text">You caught em all!</p>
{/if}

<style>
    .header {
        font-family: "Comic Sans MS";
        font-size: 1.5em;
    }

    .card {
        border: 1px solid black;
        border-radius: 5px;
        margin: 15px;
        padding: 5px 12px;
    }

    .card-details {
        display: flex;
        flex-direction: row;
    }
    .detail-column {
        margin: 8px;
        width: 200px;
    }

    .pokemon-name {
        text-transform: capitalize;
    }

    .regular-text {
        font-family: "Comic Sans MS";
        font-size: 1em;
    }

    .small-text {
        font-family: "Comic Sans MS";
        font-size: 0.8em;
    }

    img {
        border: 1px solid black;
        border-radius: 5px;
        height: 150px;
        width: 150px;
    }
</style>
