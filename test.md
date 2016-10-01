
test.py

    import time
    import datetime
    from gtwisted.core import reactor
    from app.share.util import dateutil

    isOpen = False #是否开始BOSS战
    INTERVAL_1_HOUR = 1 * 5 #每隔多少时间检测一次BOSS战开启时间是否变动
    def call_battleWbAt(arg):
        print "battleWbAt"
    def call_retentionWbAt(arg):
        print "retentionWbAt"
    def call_end(arg):
        global isOpen
        isOpen = False
        print "call_end"


    def flashWorldBossStartTime(interval):

        print  "flashWorldBossStartTime", time.time(), "interval", interval


        WORLD_BOSS_START_TM = [14, 40, 0]
        prepareWbAt = dateutil.truncateTm(time.time(), WORLD_BOSS_START_TM)  # 准备时间点
        print "---------------- silent == 99999999999999999999999 prepareWbAt = ", prepareWbAt
        global isOpen
        if prepareWbAt > time.time() and not isOpen:
            isOpen = True
            battleWbAt =  prepareWbAt + 10 # 战斗时间点
            retentionWbAt = battleWbAt + 10 # 滞留时间点
            endWbAt = battleWbAt + 10 # 结束时间点
            print "---------------- silent == 99999999999999999999999 battleWbAt = ", battleWbAt
            print "------------- silent == 99999999999999999999999 retentionWbAt = ", retentionWbAt
            tm1  = 111111111 #战斗时间点和当前时间差
            tm2  = 22222222  #滞留时间点和当前时间差
            tm3  = 22222222  #结束时间点和当前时间差
            reactor.callLater(tm1, call_battleWbAt);
            reactor.callLater(tm2, call_retentionWbAt);
            reactor.callLater(tm3, call_end);

        reactor.callLater(INTERVAL_1_HOUR, flashWorldBossStartTime,INTERVAL_1_HOUR)
    # 每五秒检测一次BOSS战开始时间
    reactor.callLater(INTERVAL_1_HOUR, flashWorldBossStartTime,INTERVAL_1_HOUR);