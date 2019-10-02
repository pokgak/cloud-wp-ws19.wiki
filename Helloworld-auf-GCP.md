1. Bei GCP registrieren und Projekt erstellen, **PROJECT_ID: ornate-antler-254609**
2. Beispielanwendung implementieren

Helloworld implementiert nach dem [Beispiel von Google](https://cloud.google.com/run/docs/quickstarts/build-and-deploy?_ga=2.157219451.-1936723126.1569971483).

3. Dockerfile anlegen, im Verzeichnis der Anwendung
4. Lokale Anwendungen installieren (Docker, Google Cloud SDK)
5. Anwendung mit Google Cloud SDK hochladen

`gcloud auth login` -- Login im SDK

`gcloud config set project ornate-antler-254609` -- Projekt in das SDK einbinden

`gcloud builds submit --tag eu.gcr.io/ornate-antler-254609/helloworld` -- Bezeichnung nach Muster: [HOSTNAME]/[PROJECT_ID]/[IMAGE]. Anwendung ins Projekt übertragen und bauen. Image wird innerhalb eines Containers gebaut.

`gcloud container images list-tags eu.gcr.io/ornate-antler-254609/helloworld` -- Auflistung der aktuellen Revisionen des Images.

6. Image in unter **Cloud Run** auf der Google Cloud Platform deployen.  

Link zur deployeden Webanwendung:
https://helloworld-4ergqeef4a-ew.a.run.app/