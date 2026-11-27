15.91-io r121

r120 (Driver90) + из tess r120–r121:
- SKIP_SEND_NEW_PUSH: ошибка ERROR_ORDER/SEND_NEW_PUSH («номер уже существующий абонент»)
  — строка пропускается сразу, без повторов, и до, и после подтверждения;
- SUCCESS_TRACE: трейс успешных строк в confirm_success.jsonl (только журнал).
Не перенесено: ANTIBOT_STEALTH (маскировка автоматизации от защиты сайта).
Обновления — только из germasiks-web/Driver90.

Обновление: кнопка «⬆️ Обновить бота» или  sudo beeline-update
