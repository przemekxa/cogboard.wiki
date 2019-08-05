## How to debug

#### Normal debugging
Uncomment line in `Dockerfile`
```dockerfile
RUN sed -i 's/# JVM_DEBUG=/JVM_DEBUG=/g' /usr/local/knotx/bin/knotx
```

#### Startup debugging - use this when debugging `start()` methods
Uncomment line in `Dockerfile`
```dockerfile
RUN sed -i 's/suspend=n/suspend=y/g' /usr/local/knotx/bin/knotx
```

Comment out health-check section from `Dockerfile`
```dockerfile
#HEALTHCHECK --interval=5s --timeout=2s --retries=12 \
#  CMD curl --silent --fail localhost:8092/healthcheck || exit 1
```

**IMPORTANT !** - Make sure that `CMD [ "knotx", "run-knotx" ]` is a last command in `Dockerfile`