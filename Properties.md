# 킬빌 profile

org.killbill.dao.url=jdbc:mysql://localhost:3306/killbill
org.killbill.dao.user=killbill
org.killbill.dao.password=killbill

# 킬빌 osgi
org.killbill.billing.osgi.dao.url=jdbc:mysql://localhost:3306/killbill
org.killbill.billing.osgi.dao.user=killbill
org.killbill.billing.osgi.dao.password=killbill
org.killbill.osgi.bundle.install.dir=/var/tmp/bundles

# 메모리
-Xms256m
-Xmx2048m
-XX:MaxPermSize=256m

# 테스트 모드(타임 변경)
org.killbill.server.test.mode=true

# Kaui properties
kaui.db.adapter=jdbcmysql
kaui.db.url=jdbc:mysql://localhost/killbill
kaui.db.username=killbill
kaui.db.password=killbill

# 킬빌 큐 모드
org.killbill.notificationq.main.queue.mode=POLLING
org.killbill.persistent.bus.external.queue.mode=POLLING
org.killbill.persistent.bus.main.queue.mode=POLLING

# 킬빌 아날리틱스 이벤트 리스터 타겟 테이블
org.killbill.notificationq.analytics.tableName=analytics_notifications
org.killbill.notificationq.analytics.historyTableName=analytics_notifications_history