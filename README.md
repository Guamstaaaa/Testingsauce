# Meteor Dash

A small browser game that works on a Chromebook, phone, or computer. No installs or dependencies are needed.

## Play locally

From this folder, start a web server:

```sh
python3 -m http.server 8000 --bind 0.0.0.0
```

Open the forwarded port **8000** in your development environment, then open the provided URL on your Chromebook. If both devices are on the same network, you can also visit `http://<computer-ip>:8000`.

Use the **← / →** arrow keys, **A / D**, or the on-screen buttons to steer and dodge meteors. Your best time is saved in the browser.
