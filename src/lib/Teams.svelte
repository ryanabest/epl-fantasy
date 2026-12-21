<script>
  let { year, teams, eplTeams } = $props();
  import { onMount } from "svelte";
  import { formatNum, eplTeamDisplayNameLookup } from "../js/utils/format";
  import Sparkline from "./Sparkline.svelte";
  const teamsSorted = $derived(teams.sort((a, b) => b.points - a.points));
  const eplTeamSet = $derived(new Set(eplTeams || []));
  const isEplTeam = (teamName) => eplTeamSet.has(teamName);

  const setTeamExpanded = (parent, expand) => {
    parent.classList.toggle('no-margin-bottom', !expand);
    const table = parent.querySelector('.table-cont');
    table.style.maxHeight = expand ? table.scrollHeight + 'px' : '0px';
  }

  onMount(() => {
    document.querySelectorAll('div.team').forEach(parent => setTeamExpanded(parent, true));

    // Re-measure when the table's size changes (e.g. web fonts finishing loading,
    // which Firefox can do after the initial measurement) so rows aren't clipped.
    const observer = new ResizeObserver(entries => {
      entries.forEach(({ target }) => {
        const cont = target.closest('.table-cont');
        if (cont && cont.style.maxHeight !== '0px') {
          cont.style.maxHeight = cont.scrollHeight + 'px';
        }
      });
    });
    document.querySelectorAll('div.team table').forEach(t => observer.observe(t));
    return () => observer.disconnect();
  });

  const handleTeamClick = (e) => {
    const parent = e.target.parentNode;
    const table = parent.querySelector('.table-cont');
    const isCollapsed = table.style.maxHeight === '0px';
    setTeamExpanded(parent, isCollapsed);
  }

  let allExpanded = $state(true);

  const handleExpandAllClick = () => {
    allExpanded = !allExpanded;
    document.querySelectorAll('div.team').forEach(parent => setTeamExpanded(parent, allExpanded));
  }

  const maxPts = $derived(Math.max(...teams.map(d => d.points)));
</script>


<button class="expand-all" onclick={handleExpandAllClick}>
  {allExpanded ? '– Collapse all' : '+ Expand all'}
</button>

{#each teamsSorted as team (team.team)}
  <div class=team>
    <button class=h2 onclick={(e) => handleTeamClick(e)}>
      <span>{team.team}</span>
      <span class=points>{team.points} point{team.points === 1 ? '' : 's'}</span>
    </button>
    <Sparkline team={team} maxPts={maxPts} year={year} />
    <div class=table-cont>
      <table>
        <tbody>
          <tr>
            <th class=player>&nbsp;</th>
            <th class=team>&nbsp;</th>
            <th class=goals>G</th>
            <th class=assists>A</th>
            <th class=own_goals>OG</th>
            <th class=points>Pts</th>
          </tr>
          {#each team.players.sort((a, b) => {
            const aEpl = isEplTeam(a.playerTeam);
            const bEpl = isEplTeam(b.playerTeam);
            if (aEpl !== bEpl) return aEpl ? -1 : 1;
            if (a.stats.points > b.stats.points) return -1;
            else if (a.stats.points < b.stats.points) return 1;
            else if (a.stats.goals > b.stats.goals) return -1;
            else if (a.stats.goals < b.stats.goals) return 1;
            else if (a.stats.assists > b.stats.assists) return -1;
            else if (a.stats.assists < b.stats.assists) return 1;
            else if (a.stats.own_goals > b.stats.own_goals) return 1;
            else if (a.stats.own_goals < b.stats.own_goals) return -1;
            else return 1;
          }) as player (player.playerName)}
            <tr class:non-epl={!isEplTeam(player.playerTeam)}>
              <td class=player>
                {player.playerName}
                {#if player.jersey && isEplTeam(player.playerTeam)}<span class=pos>#{player.jersey}</span>{/if}
              </td>
              <td class=team>{eplTeamDisplayNameLookup[player.playerTeam] || player.playerTeam}</td>
              <td class=goals>{formatNum(player.stats.goals)}</td>
              <td class=assists>{formatNum(player.stats.assists)}</td>
              <td class=own_goals>{formatNum(player.stats.own_goals)}</td>
              <td class=points>{formatNum(player.stats.points)}</td>
            </tr>
          {/each}
          <tr class=total>
            <td class=player>&nbsp;</td>
            <td class=team>&nbsp;</td>
            <td class=goals>{formatNum(team.players.map(d => d.stats.goals).reduce((a, b) => a + b))}</td>
            <td class=assists>{formatNum(team.players.map(d => d.stats.assists).reduce((a, b) => a + b))}</td>
            <td class=own_goals>{formatNum(team.players.map(d => d.stats.own_goals).reduce((a, b) => a + b))}</td>
            <td class=points>{formatNum(team.players.map(d => d.stats.points).reduce((a, b) => a + b))}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
{/each}

<style lang="scss">
  @use '../style/partials/variables';

  button.expand-all {
    display: block;
    margin: 0 auto 44px auto;
    background: none;
    color: variables.$black-btn;
    border: none;
    font-family: variables.$mono;
    font-size: 14px;
    font-weight: 400;
    cursor: pointer;
    text-decoration: underline;
    text-underline-offset: 2px;
  }

  button.expand-all:hover {
    color: variables.$blue-highlight;
  }

  .team {
    margin: 0px auto 100px auto;
    max-width: 600px;
    position: relative;
    &:global(.no-margin-bottom) {
      margin-bottom: 25px;
    }
    button.h2 {
      background: none;
      color: inherit;
      border: none;
      padding: 0;
      font: inherit;
      cursor: pointer;
      outline: inherit;

      font-weight: 700;
      margin-bottom: 5px;
      span {
        pointer-events: none;
        background-image: linear-gradient(to top, variables.$gray-dark-background 45%, rgba(0,0,0,0) 40%);
        font-family: variables.$sans;
        font-size: 24px;
        margin-bottom: 5px;
        &.points {
          font-family: variables.$mono;
          color: variables.$gray-text;
          font-size: 20px;
          margin-left: 5px;
          text-transform: uppercase;
        }
      }
    }
  }

  .table-cont {
    max-height: 500px;
    overflow: hidden;
    transition: max-height 0.2s ease-out;
    @media screen and (max-width: variables.$M) {
      overflow-x: scroll;
      max-height: 1000px;
    }
  }

  table {
    width: 100%;
    margin: auto;
    tr {
      th {
        font-family: variables.$sans;
        font-size: 12px;
        font-weight: 700;
        text-align: center;
        height: 15px;
      }
      td {
        text-wrap: balance;
        vertical-align: middle;
        padding: 5px;
        font-size: 16px;
        font-family: variables.$sans;
        @media screen and (max-width: variables.$M) {
          font-size: 15px;
        }
        &.player {
          padding-left: 0px;
          white-space: nowrap;
          @media screen and (max-width: variables.$M) {
            white-space: normal;
          }
        }
        &.goals, &.assists, &.points, &.own_goals {
          text-align: center;
          width: 50px;
          @media screen and (max-width: variables.$M) {
            width: 25px;
          }
        }
        &.points {
          font-weight: 700;
          background: variables.$gray-background;
        }
        span.pos {
          color: variables.$gray-text;
          font-family: variables.$mono;
          font-weight: 700;
          font-size: 12px;
          @media screen and (max-width: variables.$M) {
            font-size: 10px;
          }
        }
      }
      &.non-epl td.player, &.non-epl td.team {
        color: rgba(variables.$black, 0.5);
      }
      &:not(:last-child) {
        td {
          border-bottom: 1px dotted variables.$gray-grid;
        }
      }
    }
  }
</style>