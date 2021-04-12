# Troubleshooting

## webOS

### Failure to start session

Please check that:

1. Have you updated Moonlight to newest version?
2. Are you using beta version of GeForce Experience? Sometimes beta version will break compatibility

### Blank screens

Please check that:

1. What is your webOS version? It can be found in Settings -> About
2. What is the decoder currently being used? It can be found in Settings -> About
3. Have you tried lowering the bitrate? Many lagging/blank screens/crashing are caused by too high bitrate.
4. Have you tried different resolutions and framerates?
5. Does other Moonlight clients working? For example Android version

### Crashes

When Moonlight crashes, system will generate a crash report and store in `/tmp/faultmanager/crash` automatically. You can grab the file via SFTP. Or easier method below:

for webOS SDK CLI:

```
ares-novacom -r "zcat /tmp/faultmanager/crash/*.gz"
```

for webOS OSE ares-cli:

```
ares-shell -r "zcat /tmp/faultmanager/crash/*.gz"
```

You can grab the output and attach in issue description.

Also, you can run Moonlight from command line directly to see if there are any libraries not linked:

```
ares-novacom -r 'export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/media/developer/apps/usr/palm/applications/com.limelight.webos/lib;/media/developer/apps/usr/palm/applications/com.limelight.webos/moonlight'
```