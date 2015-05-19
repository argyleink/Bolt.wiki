```folder
build/
  dev/
  www/
```

Huge because dev builds produce **legible debuggable** code. While prod builds produce **turbo crunched and concatenated** code, also served super cached with a dynamically generated appcache manifest. Sucks to untest a site that uses appcache manifests, cuz man they're effective.

Easily test both builds locally before deployment. `grunt` for a dev build, and `grunt --prod` for turbo crunched. Each launch their own local server, so you know for a fact that you're deploying a solid build. 