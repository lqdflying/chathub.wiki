# Artifacts

Artifacts is the durable gallery for images generated in the Image workspace.
It is a top-level destination immediately below **Tools** on desktop and a
dedicated **Artifacts** tab on mobile. Open it directly at `/artifacts`.

## What appears here

The gallery is scoped to the active account and contains successful generated
image files recorded by the server. It does not contain ordinary uploads or
temporary generation thumbnails. Use the name search, newest/oldest sort, and
pagination controls to find an image. Select an image to preview it or use the
download action on its card.

Artifacts are independent of Image Topics. Removing a topic or cleaning Image
history does not remove the generated files shown here.

## Housekeep Image history

Housekeeping is available from the overflow menu in the Image Topics panel. It
is a manual operation with a preview. Choose either:

- **All history** to process every eligible topic.
- **Older than** to process topics whose latest activity is older than the
  chosen number of days (30 days by default).

Topics with a pending or processing generation are skipped. The server
rechecks candidates while holding topic-row locks before deleting them, so a
generation that starts during the preview cannot be removed accidentally.

Housekeeping removes the topic, its generation batches and generation records,
and disposable topic covers or generation thumbnails. It never removes the
`files` or `global_files` rows for generated originals and never asks object
storage to delete a durable artifact URL. If object-storage cleanup fails after
the database transaction, the history deletion still completes; disposable
history media may remain orphaned, but generated originals are unaffected.

Individual topic deletion uses the same active-generation protection. An active
topic must finish before it can be deleted.
