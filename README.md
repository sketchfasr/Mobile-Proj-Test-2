11-29 14:11:20.085 31626 31626 E XTABLES : /system/etc/xtables.lock locked
11-29 14:11:20.085 31626 31626 E IP6TABLES-RESTORE-LIB: line 137388, table 'filter'
11-29 14:11:20.085 31626 31626 E IP6TABLES-RESTORE-LIB: line 137389 read
11-29 14:11:20.085 31626 31626 E IP6TABLES-RESTORE-LIB: calling do_command(11, argv, &filter, handle):
11-29 14:11:20.085 31626 31626 E IP6TABLES-RESTORE-LIB: command: [/system/bin/ip6tables-restore,-t,filter,-D,tc_limiter,-m,owner,--uid-owner,10108,-j,RETURN,]
11-29 14:11:20.085 31626 31626 E IP6TABLES-RESTORE-LIB: line 137390 read
11-29 14:11:20.085 31626 31626 E IP6TABLES-RESTORE-LIB: Calling commit
11-29 14:11:20.085  5755 13230 I Module  : DeviceLockedStatusModuleProvider$Module.updateDeviceLockedStatusInternal():119 repeatCheckTimes = 0, locked = false
11-29 14:11:20.085 31626 31626 E IP6TABLES-RESTORE-LIB: line 137391 read
11-29 14:11:20.086  5755 13230 I Module  : DeviceLockedStatusModuleProvider$Module.updateDeviceLockedStatusInternal():119 repeatCheckTimes = 1, locked = false
11-29 14:11:20.086 21802 21802 D Launcher.Lifecycle: onStop:UserHandle{0},2609c39,false
11-29 14:11:20.091 23351 23351 D lowmemorykiller: medium pressure event polling check
11-29 14:11:20.091 23351 23351 E lowmemorykiller: Error opening /sys/kernel/debug/tracing/trace_marker; errno=2
11-29 14:11:20.091 23351 23351 D lowmemorykiller: thrashing: 0% thrashing_limit: 10%
11-29 14:11:20.091 23351 23351 E lowmemorykiller: Error opening /sys/kernel/debug/tracing/trace_marker; errno=2
11-29 14:11:20.091 23351 23351 D lowmemorykiller: Not killing for medium pressure event polling check
11-29 14:11:20.092 23351 23351 E lowmemorykiller: Error opening /sys/kernel/debug/tracing/trace_marker; errno=2
11-29 14:11:20.094  1047 10903 I vendor.qti.hardware.servicetracker@1.2-service: Activity state is changed to : 6
11-29 14:11:20.094  1047 10903 I vendor.qti.hardware.servicetracker@1.2-service: Activity state is changed to : 6
11-29 14:11:20.106  1117  1117 D SurfaceFlinger: Launcher Changed hasLauncher=0# Mobile-Proj-Test-2


Could not obtain the lobby authentication nonce (TlsTimeoutException; sent 8 UDP packet(s), received 1 from 96.46.177.132:22025; first response: record version FEFD, epoch 0, content 22, handshake 3, 48 bytes, record length 35, message sequence 0, handshake length 23, fragment 0+23, server version FEFD, cookie 20; outbound: 1 ClientHello(s) without cookie, 6 with cookie)

dawg... i just realized i left this public. this was supposed to be for me to quickly move logs from my phone to pc. this needs to be taken down lmao
