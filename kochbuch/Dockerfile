# Das Programm ist statisch gelinkt und braucht kein Grundsystem.
# Schlüssel und Zertifikat erzeugt der Server beim ersten Start in /data/tls;
# die App koppelt sich beim ersten Kontakt per Fingerabdruck.
FROM scratch
COPY kochbuch-server /kochbuch-server
ENTRYPOINT ["/kochbuch-server", "--data", "/data", "serve", "--options", "/data/options.json"]
