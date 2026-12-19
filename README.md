# pr-badges

Badges for the top of a pull request description, kept public so they show everywhere, including the GitHub app.

## Review tier

- ![Review tier 1: Skim review](badges/tier-1.svg) Nothing that runs changes.
- ![Review tier 2: Standard review](badges/tier-2.svg) Ordinary code in one module.
- ![Review tier 3: Careful review](badges/tier-3.svg) Crosses modules or touches shared contracts, CI or the build.
- ![Review tier 4: Deep review](badges/tier-4.svg) Can't be undone, or touches auth, secrets, payments or production.

## Rollback

- ![Rollback: clean](badges/rollback-clean.svg) A git revert fully undoes it.
- ![Rollback: steps](badges/rollback-steps.svg) A revert plus manual steps.
- ![Rollback: none](badges/rollback-none.svg) Can't be undone.

## Blast radius

- ![Blast radius: none](badges/blast-none.svg) Nothing else is affected.
- ![Blast radius: module](badges/blast-module.svg) One module.
- ![Blast radius: service](badges/blast-service.svg) One service.
- ![Blast radius: consumers](badges/blast-consumers.svg) Code or services that depend on it.
- ![Blast radius: users](badges/blast-users.svg) End users.
- ![Blast radius: data](badges/blast-data.svg) Stored data.
