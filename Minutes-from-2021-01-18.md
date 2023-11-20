Attendees: Kamil, Matthias, Pawel Zak, Bartlomiej, Maciej, Piotr Dresler

## New meeting series

  - Switch to bluejeans: <https://bluejeans.com/6990858301>

## CI

  - CI for collectd6 is much more relaxed - that's why it passes (in comparison to collectd5/main)
  - centOS6 check should be removed for collectd 5.x
  - After removing travis-ci it still fails/waits (how is it configured?)

## collectd 6.0

  - Community needs to check PRs with migration and checks if they don't break API
      - Matthias will look at: disk, uptime, user
      - accept PRs with glitches (to fix in the future)
  - Need to fix migration guide (if something doesn’t work):
      - <https://collectd.org/wiki/index.php/V5_to_v6_migration_guide>
  - List with status of plugins:
      - <https://docs.google.com/spreadsheets/d/1ss4NJeJ00CwAmGgIRGQ2EJM9LFifPPrJcq_c0tGN_vY/edit#gid=741037669>
  - Use project to track collectd6 work: <https://github.com/orgs/collectd/projects/1>
