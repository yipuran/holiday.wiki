# Holiday の使い方

## Java版
- 実行サンプル
```java
Holiday holiday = new Holiday(2026);

System.out.println("-------- arrayDate() ----------");
for(LocalDate d : holiday.arrayDate()){
  System.out.println( d );
}
System.out.println("--------- listHolidayDate()  ---------");
for(HolidayDate d : holiday.listHolidayDate()){
  System.out.println( d );
}
System.out.println("--------- Holiday.listHolidayDate(2026) ---------");
for(HolidayDate d : Holiday.listHolidayDate(2022)){
  System.out.println( d );
}
System.out.println("--------- Holiday.listHolidays(2026) ---------");
for(Map.Entry<LocalDate, String> e : Holiday.listHolidays(2026)) {
  System.out.println( e.getKey() + ":"+ e.getValue() );
}
System.out.println("--------- Holiday.listHolidayDate(2026, 9) ---------");
for(HolidayDate d : Holiday.listHolidayDate(2026, 9)) {
  System.out.println( d );
}
System.out.println("--------- Holiday.listHolidayBundle(2026) ---------");
for(HolidayBundle d : Holiday.listHolidayBundle(2026)) {
  System.out.println( d );
}
System.out.println("--------- Holiday.listHolidayBundle(2026, 5) ---------");
for(HolidayBundle d : Holiday.listHolidayBundle(2026, 5)) {
  System.out.println( d );
}
System.out.println("--------- Holiday.isHoliday(LocalDate.of(2026, 9, 22) ---------");
System.out.println( Holiday.isHoliday(LocalDate.of(2026, 9, 22)) );

System.out.println("--------- Holiday.getNatinalHoliday(2026) ---------");
for(LocalDate d:Holiday.getNatinalHoliday(2026)) {
  System.out.println( d );
}
System.out.println("--------- Holiday.arrayDate(2026, 9) ---------");
for(LocalDate d : Holiday.arrayDate(2026, 9)) {
  System.out.println( d );
}
System.out.println("--------- Holiday.arrayDays(2026, 9) ---------");
for(int d : Holiday.arrayDays(2026, 9)) {
  System.out.println( d );
}
```
- 結果
```
-------- arrayDate() ----------
2026-01-01
2026-01-12
2026-02-11
2026-02-23
2026-03-20
2026-04-29
2026-05-03
2026-05-04
2026-05-05
2026-05-06
2026-07-20
2026-08-11
2026-09-21
2026-09-22
2026-09-23
2026-10-12
2026-11-03
2026-11-23
--------- listHolidayDate()  ---------
2026-01-01 元旦
2026-01-12 成人の日
2026-02-11 建国記念日
2026-02-23 天皇誕生日
2026-03-20 春分の日
2026-04-29 昭和の日
2026-05-03 憲法記念日
2026-05-04 みどりの日
2026-05-05 こどもの日
2026-05-06 振替休日（憲法記念日）
2026-07-20 海の日
2026-08-11 山の日
2026-09-21 敬老の日
2026-09-22 国民の休日
2026-09-23 秋分の日
2026-10-12 スポーツの日
2026-11-03 文化の日
2026-11-23 勤労感謝の日
--------- Holiday.listHolidayDate(2026) ---------
2022-01-01 元旦
2022-01-10 成人の日
2022-02-11 建国記念日
2022-02-23 天皇誕生日
2022-03-21 春分の日
2022-04-29 昭和の日
2022-05-03 憲法記念日
2022-05-04 みどりの日
2022-05-05 こどもの日
2022-07-18 海の日
2022-08-11 山の日
2022-09-19 敬老の日
2022-09-23 秋分の日
2022-10-10 スポーツの日
2022-11-03 文化の日
2022-11-23 勤労感謝の日
--------- Holiday.listHolidays(2026) ---------
2026-01-01:元旦
2026-01-12:成人の日
2026-02-11:建国記念日
2026-02-23:天皇誕生日
2026-03-20:春分の日
2026-04-29:昭和の日
2026-05-03:憲法記念日
2026-05-04:みどりの日
2026-05-05:こどもの日
2026-05-06:振替休日（憲法記念日）
2026-07-20:海の日
2026-08-11:山の日
2026-09-21:敬老の日
2026-09-22:国民の休日
2026-09-23:秋分の日
2026-10-12:スポーツの日
2026-11-03:文化の日
2026-11-23:勤労感謝の日
--------- Holiday.listHolidayDate(2026, 9) ---------
2026-09-21 敬老の日
2026-09-22 国民の休日
2026-09-23 秋分の日
--------- Holiday.listHolidayBundle(2026) ---------
2026-01-01:元旦
2026-01-12:成人の日
2026-02-11:建国記念日
2026-02-23:天皇誕生日
2026-03-20:春分の日
2026-04-29:昭和の日
2026-05-03:憲法記念日
2026-05-04:みどりの日
2026-05-05:こどもの日
2026-07-20:海の日
2026-08-11:山の日
2026-09-21:敬老の日
2026-09-23:秋分の日
2026-10-12:スポーツの日
2026-11-03:文化の日
2026-11-23:勤労感謝の日
--------- Holiday.listHolidayBundle(2026, 5) ---------
2026-05-03:憲法記念日
2026-05-04:みどりの日
2026-05-05:こどもの日
--------- Holiday.isHoliday(LocalDate.of(2026, 9, 22) ---------
true
--------- Holiday.getNatinalHoliday(2026) ---------
2026-09-22
--------- Holiday.arrayDate(2026, 9) ---------
2026-09-21
2026-09-22
2026-09-23
--------- Holiday.arrayDays(2026, 9) ---------
21
22
23
```
### HolidayDate
HolidayDate クラスは、Holiday の中で定義しているクラスで
LocalDate と、祝日名（休日名）である文字列 description をラップしたクラス

## JavaScript版
祝日のJSONとして以下の書式を採用している。
```JSON
　　{ "date":"2026-07-20", "description":"海の日", "week":"月" }
```
