# API/socket — nháp
Command {commandId,roomId,type,payload}; identity lấy từ session. Ack {commandId,ok,errorCode,serverTime,stateVersion}. Snapshot/delta có version, serverTime, phase, endsAt; resync nếu thiếu version.
Client→server: room:create/join/start/reconnect; state:resync; order:move {sourceId,targetId,troops,mode}; order:cancel {orderId}; recruit {territoryId,troops}; build {territoryId,type}; scout {targetId}; war:declare {targetCountryId}; chat:send {channel,to?,text}; treaty:propose {to,type,terms,expiresAt}; treaty:accept/reject/break {treatyId}.
Server→client: room:state, game:snapshot/delta/phase/finished, command:ack, battle:result, order:update, chat:message, messenger:delivered, treaty:update. Chỉ gửi người có quyền.
Errors: INVALID_ORDER, NOT_OWNER, NOT_ADJACENT, INSUFFICIENT_RESOURCES, INSUFFICIENT_TROOPS, PROTECTED, TREATY_BLOCKED, WAR_CAPACITY, EXPIRED, STALE_VERSION, ROOM_NOT_FOUND, RATE_LIMITED.
MVP snapshot lọc định kỳ thay delta. Contract chưa đóng băng.
