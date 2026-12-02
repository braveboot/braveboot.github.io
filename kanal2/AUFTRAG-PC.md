Auftrag: Die Content-Maschine soll zwei YouTube-Kanäle gleichzeitig bespielen.

Hintergrund: Der zweite Kanal heißt jetzt „Kassenzettel“ (Geld im Alltag, Verbraucherthemen).
In Supabase gibt es dafür schon das Themen-Profil „Kassenzettel“
(id f3e91010-2240-44e5-bd25-0e4ae3f5418b, youtube_channel = 'maerchen', also der schon verbundene
zweite YouTube-Kanal). Das Profil „YouTube-Trends“ (Hauptkanal, youtube_channel = 'main') bleibt aktiv
und unverändert. „Fennimors Märchen“ bitte archivieren (is_archived = true).

Bisher plant der Zeitplan nur für EIN Profil (settings.active_theme_profile_id, getActiveThemeProfile
in src/lib/schedule/plan-day.ts) mit settings.schedule_hours = [8, 13].

Was zu tun ist:
1. Zuerst die 4 ungepushten Commits und die offenen Änderungen auf main sichern (committen und pushen),
   damit nichts verloren geht.
2. Zeitplan auf mehrere Profile erweitern: jedes nicht archivierte Profil mit eigenem Kanal kann eigene
   Sendezeiten haben (z. B. neue Spalte theme_profiles.schedule_hours, per Migration).
   Hauptkanal bleibt bei 8 und 13 Uhr, Kassenzettel bekommt 11 und 17 Uhr.
   planDay, Nachplanen (planReplacementTopic), Wochenplan und Autopilot müssen pro Profil laufen.
   Es darf immer nur ein Video gleichzeitig rendern (der PC schafft nicht zwei).
3. Upload: prüfen, dass Videos eines Profils mit youtube_channel = 'maerchen' wirklich mit dem Token des
   zweiten Kanals hochgeladen werden und nie auf dem Hauptkanal landen. Den zweiten Kanal vorher mit
   einem Abruf der eigenen Kanal-Infos prüfen (Name soll „Kassenzettel“ sein).
   Falls kein Token für den zweiten Kanal mehr gültig ist: Bescheid geben, dann verbindet Torsten ihn neu.
4. Kassenzettel-Videos: Fakten-Check muss laufen (Zahlen, Preise, Gesetze), Werbung nur kennzeichnen,
   wenn ein Produkt drin ist, KI-Kennzeichnung an, nicht „für Kinder“.
5. Testen: ein Kassenzettel-Video für heute 17 Uhr planen und produzieren lassen. Vor dem Hochladen
   Titel und Kanal anzeigen. Der Hauptkanal darf dabei nicht gestört werden.
   Umbau und Neustart der Maschine nicht während einer laufenden Produktion.
6. Am Ende in einfachen Worten berichten: was geändert wurde, ob das Testvideo auf dem richtigen
   Kanal gelandet ist, und alles committen und pushen.
