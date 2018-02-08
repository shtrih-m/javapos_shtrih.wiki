# Добро пожаловать в Shtrih JavaPOS wiki!

## Часто задаваемые вопросы
### Как создать объект принтера
Можно работать через API предоставляемое JPOS, но драйвер содержит множество DIO-команд специфичных для устройств Штрих-М, поэтому рекомендуется использовать обертку поставляемую с драйвером:
`printer = new ShtrihFiscalPrinter(new FiscalPrinter());`.

Для указания директории в которой будут храниться все файлы драйвера можно использовать метод: `SysUtils.setFilesPath(String value);`.
### Как подключиться к устройству
Конфигурация устройства осуществляется через jpos.xml. Подключение производится согласно стандарту JPOS:
```Java
// В open передаем имя устройства указанное в jpos.xml
printer.open("ShtrihFptr");
// 3000 в данном случае таймаут в миллисекундах, некоторые реализации портов,
// например, Blutooth его игнорируют
printer.claim(3000);
printer.setDeviceEnabled(true);
```
### Как отключиться от устройства
`printer.close();`

### Как открыть/закрыть смену, напечатать X-отчет
Смена открывается драйвером автоматически при начале печати чека. Вручную смену можно открыть подав команду `printer.openFiscalDay()`.

Смена закрывается печатью Z-отчета: `printer.printZReport()`.
X-отчет: `printer.printXReport()`.

### Как напечатать чек прихода/расхода и их возвратов

```Java
// Задаем тип чека SMFPTR_RT_SALE, SMFPTR_RT_RETSALE, SMFPTR_RT_BUY, SMFPTR_RT_RETBUY
printer.setFiscalReceiptType(SmFptrConst.SMFPTR_RT_SALE);

// Указываем систему налогообложения
printer.setParameter(SmFptrConst.SMFPTR_DIO_PARAM_TAX_SYSTEM, 1);

// Начинаем фискальный документ
printer.beginFiscalReceipt(true);

int oldFontNumber = printer.getFontNumber();
printer.setFontNumber(5);
try {
    // Запись телефона покупателя
    printer.fsWriteCustomerPhone("+79006009090");
}finally {
    printer.setFontNumber(oldFontNumber);
}
// Печать строки шрифтом 2
// Печатаем текст
printer.printRecMessage("же не манж пасижур", 2);

// Обычная позиция
printer.printRecItem("ITEM 1", 0, 1234, 0, 1000, "");

// Позиция с коррекцией на +-1 копейку
// Сумма позиции будет сброшена драйвером после вызова printRecItem
printer.setParameter(SmFptrConst.SMFPTR_DIO_PARAM_ITEM_TOTAL_AMOUNT, 1235);
printer.printRecItem("ITEM 2", 0, 1234, 0, 1000, "");

// Позиция с признаком способа расчета и признаком предмета расчета
// 1214, признак способа расчета, если не указывать будет 0
// ВНИМАНИЕ: значение сохраняется после вызова printRecItem
printer.setParameter(SmFptrConst.SMFPTR_DIO_PARAM_ITEM_PAYMENT_TYPE, 4);
// 1212, признак предмета расчета, если не указывать будет 0
// ВНИМАНИЕ: значение сохраняется после вызова printRecItem
printer.setParameter(SmFptrConst.SMFPTR_DIO_PARAM_ITEM_SUBJECT_TYPE, 1);
printer.printRecItem("ITEM 3", 0, 1234, 0, 1000, "");

// Оплата типом оплаты который привязан к jpos.xml к метке "0"
// <prop name="payType0" type="String" value="0"/>
printer.printRecTotal(0, 1235 + 1234, "0");

// Оплата типом оплаты который привязан к jpos.xml к метке "2"
// <prop name="payType2" type="String" value="2"/>
printer.printRecTotal(0, 1235, "2");

// Закрыть фискальный документ
printer.endFiscalReceipt(false);
```

### Как напечатать чек коррекции
Для печати чека коррекции есть две команды v1(fsPrintCorrectionReceipt) и v2(fsPrintCorrectionReceipt3), существование первой обусловлено историей внедрения ФН, вторая версия рекомендуется к использованию, т.к. она позволяет передать наибольшее количество параметров.

Помимо разных версий параметров существую разные версии ФФД, для печати чека коррекции при ФФД 1.0 достаточно следующей функции:

```Java
// 1173, тип коррекции: «0» – самостоятельная операция, «1» – операция по предписанию.
int correctionType = 1;
// 1054, признак расчета: «1» - коррекция прихода, «3» - коррекция расхода.
int paymentType = 1;
// 1020, сумма расчета, указанного в чеке
long total = 500;
// 1031, сумма по чеку наличными
long payments0 = 100;
// 1081, сумма по чеку электронными
long payments1 = 100;
// 1215, сумма по чеку предоплатой
long payments2 = 100;
// 1216, сумма по чеку постоплатой
long payments3 = 100;
// 1217, сумма по чеку встречным предоставлением
long payments4 = 100;
// сумма НДС чека по ставке 18%	1102
long taxTotals0 = 1;
// сумма НДС чека по ставке 10%	1103
long taxTotals1 = 2;
// 1104, сумма расчета по чеку с НДС по ставке 0%
long taxTotals2 = 3;
// 1105, сумма расчета по чеку без НДС
long taxTotals3 = 4;
// 1106, сумма НДС чека по расч. ставке 18/118
long taxTotals4 = 5;
// 1107, сумма НДС чека по расч. ставке 10/110
long taxTotals5 = 6;
// 1055, применяемая система налогообложения
int taxSystem = 1;
Object[] outParams = new Object[3];

printer.fsPrintCorrectionReceipt3(
        correctionType,
        paymentType,
        total,
        payments0,
        payments1,
        payments2,
        payments3,
        payments4,
        taxTotals0,
        taxTotals1,
        taxTotals2,
        taxTotals3,
        taxTotals4,
        taxTotals5,
        taxSystem,
        outParams);
int receiptNumber = (Integer) outParams[0];
int documentNumber = (Integer) outParams[1];
long documentDigest = (Long) outParams[2];

System.out.println("Номер чека за смену: " + receiptNumber);
System.out.println("Номер ФД: " + documentNumber);
System.out.println("Фискальный признак: " + documentDigest);
```
Но уже ФФД 1.05 и 1.1 требует наличия тэга "1174, основание для коррекции", для его записи необходимо выполнить следующую последовательность действий:
1. Начать чек коррекции
2. Записать составные части тэга 1174
3. Закрыть чек коррекции

```Java
// 1. Начинаем чек коррекции
printer.fsStartCorrectionReceipt();

// 2. Записываем составные части тэга 1174
// 1177, описание коррекции
printer.fsWriteTag(1177,"Описание коррекции");
// 1178, дата документа основания для коррекции UnixTime
printer.fsWriteTag(1178, 1507431600, 4);
// 1179, номер документа основания для коррекции
printer.fsWriteTag(1179,"1203891203");

// 3. Закрываем чек коррекции
// 1173, тип коррекции: «0» – самостоятельная операция, «1» – операция по предписанию.
int correctionType = 1;
// 1054, признак расчета: «1» - коррекция прихода, «3» - коррекция расхода.
int paymentType = 1;
// 1020, сумма расчета, указанного в чеке
long total = 500;
// 1031, сумма по чеку наличными
long payments0 = 100;
// 1081, сумма по чеку электронными
long payments1 = 100;
// 1215, сумма по чеку предоплатой
long payments2 = 100;
// 1216, сумма по чеку постоплатой
long payments3 = 100;
// 1217, сумма по чеку встречным предоставлением
long payments4 = 100;
// сумма НДС чека по ставке 18%	1102
long taxTotals0 = 1;
// сумма НДС чека по ставке 10%	1103
long taxTotals1 = 2;
// 1104, сумма расчета по чеку с НДС по ставке 0%
long taxTotals2 = 3;
// 1105, сумма расчета по чеку без НДС
long taxTotals3 = 4;
// 1106, сумма НДС чека по расч. ставке 18/118
long taxTotals4 = 5;
// 1107, сумма НДС чека по расч. ставке 10/110
long taxTotals5 = 6;
// 1055, применяемая система налогообложения
int taxSystem = 1;
Object[] outParams = new Object[3];

printer.fsPrintCorrectionReceipt3(
        correctionType,
        paymentType,
        total,
        payments0,
        payments1,
        payments2,
        payments3,
        payments4,
        taxTotals0,
        taxTotals1,
        taxTotals2,
        taxTotals3,
        taxTotals4,
        taxTotals5,
        taxSystem,
        outParams);
int receiptNumber = (Integer) outParams[0];
int documentNumber = (Integer) outParams[1];
long documentDigest = (Long) outParams[2];

System.out.println("Номер чека за смену: " + receiptNumber);
System.out.println("Номер ФД: " + documentNumber);
System.out.println("Фискальный признак: " + documentDigest);
```

### Как отменить начатый чек коррекции/фискализацию/перефискализацию
```Java
// Проверяем есть ли на текущий момент в ФН открытый чек коррекции
FSStatusInfo fsStatus = printer.fsReadStatus();
if(fsStatus.getDocType().getValue() == FSDocType.FS_DOCTYPE_CORRECTION_RECEIPT)
    printer.fsCancelDocument(); // отменяем
```

### Как напечатать дубликат чека
Для печати дубликата чека есть несколько способов:
1. Печать дубликата последнего только чека `void printDuplicateReceipt()`
2. Использовать СКЛ.
Для ее включения в jpos.xml должно стоять `<prop name="textReportEnabled" type="String" value="1"/>`
```
/**
 * Печать СКЛ за текущую смену
 */
public void printJournalCurrentDay() 

/**
 * Печать СКЛ за указанную смену
 */
public void printJournalDayNumber(int dayNumber)

/**
 * Печать документа из СКЛ с указанным номером
 */
public void printJournalDocNumber(int docNumber)

/**
 * Печать документа из СКЛ с указанным номером
 */
public void printJournalDocRange(int docNumber1, int docNumber2)
```
3. Чтение из ФН документов в виде TLV-структуры `DocumentTLV fsReadDocumentTLV(int documentNumber)`. В этом случае разбор TLV и печать чека полностью ложится на клиента.

### Как выполнить запрос на регистрацию и перерегистрацию ККТ?

```Java
/**
 * Начать отчет о регистрации
 * @param reportType
 * Тип отчета:
 *  00 – Отчет о регистрации КТТ
 *  01 – Отчет  об  изменении параметров регистрации ККТ, в связи с заменой ФН
 *  02 – Отчет  об  изменении параметров регистрации ККТ без замены ФН
 */
public void fsStartFiscalization(int reportType)

/**
 * Сформировать отчёт о регистрации
 * @param inn ИНН 1018
 * @param rnm Регистрационный номер ККТ 1037
 * @param taxSystemCode Код системы налогообложения 1062, битовое поле:
 *   0 Общая
 *   1 Упрощенная доход
 *   2 Упрощенная доход минус расход
 *   3 Единый налог на вмененный доход
 *   4 Единый сельскохозяйственный налог
 *   5 Патентная система налогообложения
 * @param operationMode Режим работы, битовое поле,
 * определяет какие тэги признаков режимов работы будут переданы в документ регистрации:
 *   0 признак шифрования 1056
 *   1 признак автономного режима 1002
 *   2 признак автоматического режима 1001
 *   3 признак расчетов за услуги 1109
 *   4 признак АС БСО 1110
 *   5 признак ККТ для расчетов только в Интернет 1108
 */
public void fsFiscalization(String inn, String rnm, int taxSystemCode, int operationMode)

/**
 * Сформировать отчёт о перерегистрации
 * @param inn ИНН 1018
 * @param rnm Регистрационный номер ККТ 1037
 * @param taxSystemCode Код системы налогообложения 1062, битовое поле:
 *   0 Общая
 *   1 Упрощенная доход
 *   2 Упрощенная доход минус расход
 *   3 Единый налог на вмененный доход
 *   4 Единый сельскохозяйственный налог
 *   5 Патентная система налогообложения
 * @param operationMode Режим работы, битовое поле,
 * определяет какие тэги признаков режимов работы будут переданы в документ перерегистрации:
 *   0 признак шифрования 1056
 *   1 признак автономного режима 1002
 *   2 признак автоматического режима 1001
 *   3 признак расчетов за услуги 1109
 *   4 признак АС БСО 1110
 *   5 признак ККТ для расчетов только в Интернет 1108
 * @param reasonCode Код причины перерегистрации 1101:
 *   1 Замена ФН
 *   2 Замена ОФД
 *   3 Изменение реквизитов
 *   4 Изменение настроек ККТ
 */
public void fsReFiscalization(String inn, String rnm, int taxSystemCode, int operationMode, int reasonCode)
```

Первый метод открывает в ФН документ указанного типа.
После этого можно записать необходимые для регистрации/перерегистрации тэги. Часть тэгов необходимых для регистрации/перерегистрации задается в таблице фискального накопителя.
Далее если указан тип отчета 0 или 1, то вызывается метод `fsFiscalization`, если 2 - `fsReFiscalization`.

### Как произвести внесение/выплату наличных
Внесение
```Java
printer.setFiscalReceiptType(FPTR_RT_CASH_IN);
printer.beginFiscalReceipt(false);
printer.printRecCash(sum);
printer.printRecTotal(sum, sum, "0");
printer.endFiscalReceipt(false);
```
Выплата
```Java
printer.setFiscalReceiptType(FPTR_RT_CASH_OUT);
printer.beginFiscalReceipt(false);
printer.printRecCash(sum);
printer.printRecTotal(sum, sum, "0");
printer.endFiscalReceipt(false);
```
