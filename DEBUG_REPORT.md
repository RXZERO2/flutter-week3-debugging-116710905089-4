# Week 3 — Flutter UI Debug Report

**Student ID:** [116710905089-4]  
**Repository URL:** [(https://github.com/RXZERO2/flutter-week3-debugging-116710905089-4.git)]  
**AI assistance used?** Yes. ใช้ AI เป็นผู้ช่วยแนะนำแนวทางการหาจุดผิดของ Layout และ Property ใน Flutter (`CrossAxisAlignment`, `Expanded`, `BoxDecoration`, `TextOverflow.ellipsis`) รวมถึงช่วยตรวจสอบความครบถ้วนตามโจทย์ ลงมือทำ ทดสอบรันผลลัพธ์จริงบน Chrome และตรวจสอบความถูกต้องผ่าน 


## Challenge 1 — Profile
**Visible problem(s):**  
- พื้นหลังหน้าจอเป็นสีเหลืองสว่าง (`Colors.yellow.shade100`) และหัวข้อบน `AppBar` ไม่ได้จัดกึ่งกลาง ตัวอักษรอ่านยาก และใช้สีม่วงที่ไม่เข้าธีม
- ระยะขอบนอกแคบมาก (`padding: 4`) และตั้งค่า `CrossAxisAlignment.end` ทำให้รูปโปรไฟล์และข้อความทั้งหมดไปกองชิดมุมขวาบน
- รูปโปรไฟล์ `CircleAvatar` มีขนาดเล็ก (`radius: 19`) และใช้สีแดง ลำดับความสำคัญของขนาดตัวอักษรสลับกัน (ชื่อเล็ก `12 px` สีแดง แต่รหัสนักศึกษาใหญ่ `28 px` สีน้ำเงิน) รวมถึงระยะห่างแนวตั้งแคบเกินไป (`2–6 px`)
- ส่วน `About Me` เป็นกล่องสีส้มแสบตา (`padding: 2`) แยกออกจากข้อความคำอธิบายด้านล่าง และปุ่ม `View Profile` ใช้สีชมพู-เหลืองที่ตัดกันจนอ่านยาก

**Widget/property changed:**  
- `Scaffold.backgroundColor` → `Colors.white`; `AppBar` → `backgroundColor: Colors.blue`, `foregroundColor: Colors.white`, `centerTitle: true`
- `Padding` รอบนอก → `EdgeInsets.all(20)`; `Column.crossAxisAlignment` → `CrossAxisAlignment.center`
- `CircleAvatar` → `radius: 40`, `backgroundColor: Colors.blue` และปรับ `Icon` ด้านในเป็น `size: 40`
- ปรับ `TextStyle` → ชื่อ (`fontSize: 21`, `FontWeight.bold`, `Colors.black87`), รหัสนักศึกษา (`fontSize: 14`, `Colors.grey`), สาขา (`fontSize: 16`, `Colors.black`) พร้อมเพิ่ม `SizedBox` คั่นระยะแนวตั้ง `10–16 px`
- กล่อง `About Me` (`Container`) → `width: double.infinity`, `padding: EdgeInsets.all(16)`, `BoxDecoration(color: Colors.blue.shade50, borderRadius: BorderRadius.circular(12))` โดยครอบ `Column` ที่รวมทั้งหัวข้อและคำอธิบายไว้ในการ์ดเดียวกัน
- `ElevatedButton.styleFrom` → `backgroundColor: Colors.blue`, `foregroundColor: Colors.white`

**Reason the fix works:**  
การเปลี่ยน `crossAxisAlignment` เป็น `center` ช่วยจัดองค์ประกอบของหน้าโปรไฟล์ให้อยู่กึ่งกลางอย่างสมดุล การเพิ่ม `Padding(20)` และ `SizedBox` ช่วยให้มีพื้นที่ว่างอ่านสบายตา การปรับขนาดตัวอักษรช่วยจัดลำดับความสำคัญของข้อมูลให้ถูกต้อง และการรวมส่วน `About Me` ไว้ใน `Container` ขอบมนสีฟ้าอ่อนช่วยให้ข้อมูลจัดเป็นสัดส่วนและคุมโทนสีน้ำเงินเดียวกันทั้งหน้า

**Before screenshot:** `screenshots/challenge1_before.png`  
**After screenshot:** `screenshots/challenge1_after.png`

---

## Challenge 2 — Courses
**Visible problem(s):**  
- เนื้อหาทั้งหมดชิดขวา (`CrossAxisAlignment.end`) มีขอบนอกเพียง `3 px` และหัวข้อ `Enrolled Courses` มีขนาดเล็ก (`12 px`) สีแดง
- รายวิชาทั้ง 3 วิชาเป็นเพียง `Column` ของไอคอนและข้อความลอยๆ ไม่มีกรอบการ์ด ไม่มีสีพื้นหลัง และมีระยะห่างแนวนอนไม่เท่ากัน (`50 px` กับ `8 px`)
- ไอคอนวิชาตรงกลาง (`Icons.calculate` ของวิชา `Data Science`) เป็นสีแดง (`Colors.red`) ต่างจากอีกสองวิชาที่เป็นสีคราม (`Colors.indigo`)
- ข้อความ `Total Courses: 3` เป็นสีชมพูขนาดเล็ก และปุ่มด้านล่างใช้พื้นหลังสีเขียวอ่อน (`Colors.lime`) บนตัวอักษรสีขาวทำให้อ่านแทบไม่ออก

**Widget/property changed:**  
- `Padding` รอบนอก → `EdgeInsets.all(20)`; `Column.crossAxisAlignment` → `CrossAxisAlignment.start`
- หัวข้อ `Enrolled Courses` → `fontSize: 22`, `FontWeight.bold`, `Colors.black87` และคั่นระยะด้านล่างด้วย `SizedBox(height: 20)`
- หุ้มแต่ละวิชาใน `Row` ด้วย `Expanded` → `Container` (`height: 125`, `padding: EdgeInsets.symmetric(vertical: 16, horizontal: 8)`, `BoxDecoration(color: Colors.indigo.shade50, borderRadius: BorderRadius.circular(12))`) และคั่นระหว่างการ์ดด้วย `SizedBox(width: 12)` เท่ากัน
- จัดเนื้อหาในการ์ดให้อยู่กึ่งกลาง (`MainAxisAlignment.center`, `CrossAxisAlignment.center`, `TextAlign.center`) และแก้สีไอคอน `Icons.calculate` จาก `Colors.red` เป็น `Colors.indigo` (`size: 28`)
- ปรับสไตล์ `Total Courses: 3` (`fontSize: 16`, `FontWeight.w600`, `Colors.black87`) และปุ่ม `ElevatedButton` (`backgroundColor: Colors.indigo`, `foregroundColor: Colors.white`) พร้อมเพิ่มระยะห่างแนวตั้ง `24 px` และ `16 px`

**Reason the fix works:**  
การใช้ `Expanded` ครอบ `Container` ของการ์ดทั้ง 3 ใบภายใน `Row` ช่วยบังคับให้การ์ดทุกใบแบ่งพื้นที่ความกว้างที่เหลือเท่าๆ กันโดยอัตโนมัติ จึงไม่เกิดปัญหาล้นจอแม้ในหน้าจอแคบ (~390 px) และการกำหนดความสูง มุมโค้ง `12` และโทนสี `Colors.indigo` ให้เหมือนกันทำให้ได้การ์ดรายวิชาที่เป็นระเบียบและมีขนาดเท่ากันทุกใบ

**Before screenshot:** `screenshots/challenge2_before.png`  
**After screenshot:** `screenshots/challenge2_after.png`

---

## Challenge 3 — Schedule
**Visible problem(s):**  
- เนื้อหาชิดขวา (`CrossAxisAlignment.end`) ระยะขอบนอกแคบ (`5 px`) และหัวข้อ `Monday` มีขนาดเล็ก (`12 px`) สีแดง
- แถวตารางเรียนทั้ง 2 คาบใช้สีพื้นหลังฉูดฉาดไม่เหมือนกัน (`Colors.yellow` และ `Colors.pink.shade100`) มี `padding` ด้านในแค่ `3 px` และไอคอนนาฬิกามีสีต่างกัน (`Colors.red` กับ `Colors.green`)
- ชื่อวิชาที่มีความยาวมากวางอยู่ใน `Row` โดยตรง ทำให้เมื่อย่อหน้าจอแคบระดับมือถือ (~390 px) ข้อความทะลุขอบขวาและเกิดแจ้งเตือน Overflow (แถบเหลือง-ดำ)
- ข้อความ `No classes on Tuesday` มีขนาดเล็ก (`11 px`) และใช้สีม่วงที่ไม่เข้ากับส่วนอื่น

**Widget/property changed:**  
- `Padding` รอบนอก → `EdgeInsets.all(20)`; `Column.crossAxisAlignment` → `CrossAxisAlignment.start`; ปรับระยะห่างแนวตั้ง `SizedBox` ทุกจุดเป็น `16 px`
- หัวข้อ `Monday` → `fontSize: 22`, `FontWeight.bold`, `Colors.black87`
- `Container` ของตารางเรียนทั้ง 2 คาบ → `padding: EdgeInsets.all(16)`, `BoxDecoration(color: Colors.indigo.shade50, borderRadius: BorderRadius.circular(12))`
- ไอคอน `Icons.schedule` ทั้ง 2 คาบ → `color: Colors.indigo`, `size: 22` และปรับข้อความเวลาให้อ่านชัด (`fontSize: 14`, `FontWeight.w600`, `Colors.indigo`)
- หุ้ม `Text` ชื่อวิชาของทั้ง 2 คาบด้วย `Expanded` พร้อมกำหนด `maxLines: 2` และ `overflow: TextOverflow.ellipsis`
- ข้อความวันอังคาร → `fontSize: 14`, `Colors.black87`

**Reason the fix works:**  
ตามปกติ `Row` ใน Flutter จะไม่จำกัดความกว้างของลูกที่ไม่ได้หุ้มด้วย Flex ทำให้ `Text` ยาวๆ ล้นทะลุจอ การนำ `Expanded` ไปครอบ `Text` ชื่อวิชาจะช่วยจำกัดขอบเขตความกว้างให้เท่ากับพื้นที่ที่เหลือต่อจากไอคอนและเวลา ทำให้ข้อความสามารถตัดขึ้นบรรทัดใหม่ได้สูงสุด 2 บรรทัดอย่างสวยงามโดยไม่เกิด Overflow ที่ความกว้าง 390 px

**Before screenshot:** `screenshots/challenge3_before.png`  
**After screenshot:** `screenshots/challenge3_after.png`  
**Narrow-screen evidence:** `screenshots/challenge3_narrow.png`

---

## Challenge 4 — Dashboard
**Visible problem(s):**  
- พื้นหลังหน้าจอเป็นสีเขียว (`Colors.green.shade100`) หัวข้อ `AppBar` ไม่ได้จัดกึ่งกลาง ระยะขอบนอกแคบมาก (`2 px`) และเนื้อหาทั้งหมดชิดขวา (`CrossAxisAlignment.end`)
- ข้อความต้อนรับ (`11 px` สีชมพู) และคำโปรย (`10 px` สีแดง) มีขนาดเล็กและสีไม่เหมาะสม
- เมนูบริการทั้ง 4 รายการไม่มีกรอบการ์ด ไอคอนเล็ก (`20 px`) ตัวอักษรเล็ก (`10 px`) และไอคอนของเมนู `Tasks` (`Icons.assignment`) เป็นสีแดงแปลกแยกจากเมนูอื่น
- กล่องประกาศใช้พื้นหลังสีส้มสด (`Colors.deepOrange`) กับตัวหนังสือสีม่วงที่อ่านยาก และปุ่ม 2 ปุ่มด้านล่างใช้สีไม่เข้ากัน (ปุ่มเหลืองตัวหนังสือขาวมี contrast ต่ำมาก และปุ่มแดงตัวหนังสือเหลือง)

**Widget/property changed:**  
- `Scaffold.backgroundColor` → `Colors.white`; `AppBar.centerTitle` → `true`; `Padding` รอบนอก → `EdgeInsets.all(20)`; `Column.crossAxisAlignment` → `CrossAxisAlignment.start`
- `Welcome, Student!` → `fontSize: 22`, `FontWeight.bold`, `Colors.black87`; `Choose a service` → `fontSize: 15`, `Colors.black54`
- หุ้มเมนูบริการทั้ง 4 อันใน `Row` ด้วย `Expanded` → `Container` (`height: 105`, `padding: EdgeInsets.symmetric(vertical: 16, horizontal: 4)`, `BoxDecoration(color: Colors.indigo.shade50, borderRadius: BorderRadius.circular(12))`) คั่นด้วย `SizedBox(width: 10)`
- ปรับไอคอนบริการทั้ง 4 อันเป็น `size: 30` สี `Colors.indigo` ทั้งหมด (แก้สีแดงของ `Icons.assignment`) และปรับข้อความกำกับเป็น `fontSize: 13`, `FontWeight.w600`
- ปรับกล่องประกาศเป็น `Container` สีอ่อนขอบมน (`width: double.infinity`, `padding: EdgeInsets.all(16)`, `Colors.indigo.shade50`, `borderRadius: 12`) และปรับปุ่มทั้งสอง (`Explore`, `Profile`) ให้ชิดซ้าย (`MainAxisAlignment.start`), คั่นด้วย `SizedBox(width: 12)`, และใช้สี `backgroundColor: Colors.indigo`, `foregroundColor: Colors.white` เหมือนกัน

**Reason the fix works:**  
การใช้พื้นหลังสีขาวร่วมกับสีหลัก `Colors.indigo` และการ์ดสีอ่อน `Colors.indigo.shade50` ทำให้ทุกส่วนในหน้า Dashboard ดูเป็นแอปพลิเคชันเดียวกัน การใช้ `Expanded` แบ่งพื้นที่การ์ดทั้ง 4 ใบช่วยให้ขนาดการ์ดเท่ากันทุกหน้าจอ และการใช้ตัวอักษรสีเข้มบนการ์ดสีอ่อนคู่กับตัวอักษรสีขาวบนปุ่มสีครามช่วยให้มี Contrast ที่ชัดเจนและอ่านง่าย

**Before screenshot:** `screenshots/challenge4_before.png`  
**After screenshot:** `screenshots/challenge4_after.png`

---

## Reflection
1. **Which error was hardest to recognize and why?**  
   ปัญหาข้อความล้นจอใน `Row` (Challenge 3) และขนาดความสูงของการ์ดเมื่อข้อความตัดบรรทัด (Challenge 2 และ 4) สังเกตเห็นได้ยากที่สุดหากเปิดดูบนหน้าจอคอมพิวเตอร์แบบเต็มจอ เพราะอาการผิดปกติจะแสดงออกมาชัดเจนก็ต่อเมื่อบีบความกว้างหน้าต่างลงให้เท่ากับขนาดหน้าจอมือถือ (~390 px) เท่านั้น

2. **What did you learn about Row, Column, and Container?**  
   ได้เรียนรู้ว่า `Row` และ `Column` ใช้ควบคุมทิศทางและการจัดตำแหน่งผ่าน `mainAxisAlignment` และ `crossAxisAlignment` โดยหากวางเนื้อหาหลายชิ้นหรือข้อความยาวใน `Row` ควรใช้ `Expanded` ร่วมด้วยเสมอเพื่อแบ่งพื้นที่ความกว้างและป้องกันปัญหา Overflow ส่วน `Container` เหมาะสำหรับการจัดกลุ่มข้อมูลให้เป็นการ์ดด้วยการกำหนด `padding`, ขนาด `width`/`height` และตกแต่งพื้นหลังกับมุมโค้งผ่าน `BoxDecoration`

3. **What would you improve if you had another 30 minutes?**  
   จะแยกโค้ดของการ์ดที่เขียนซ้ำๆ กัน (เช่น การ์ดรายวิชาในด่าน 2 หรือการ์ดเมนูบริการ 4 ใบในด่าน 4) ออกเป็น Reusable Method หรือ StatelessWidget ย่อยเพื่อให้โค้ดสั้นลงและดูแลรักษาง่ายขึ้น รวมถึงเพิ่มเส้นขอบบางๆ หรือเงาอ่อนๆ ให้ตัวการ์ดดูมีมิติมากขึ้น
