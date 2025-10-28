## Configure backend endpoints

Backend is evaluated with following precedence:

 - Environment variable: `BACKEND_<SERVICE>`, e.g. `BACKEND_COMPUTE`, `BACKEND_MIGRATOR_PM`
 - Take backend value from `config/settings/<SERVICE>` and render endpoint value, e.g. for some endpoints we use `$LOCATION`

Usually we have to define at least `$LOCATION` environment variable.

