# Print log and Spoolman

🇳🇱 Nederlands: [Printlogboek en Spoolman](NL-Printlogboek-en-Spoolman) · [Back to Home](Home)

Per model you log prints (succeeded or failed, printer, plate, weight, note). A successful print sets the model to "printed"; the library has
the filter "Previously failed". If you have Spoolman, enter its address under Settings → General (in Docker: the container name or the NAS address, e.g.
`http://spoolman:7912`). When logging you choose a spool and the usage (grams) is deducted in Spoolman. That happens first: if it fails,
nothing is logged. Deleting a log line does not reverse the usage in Spoolman.
