
---

## 1-intro Environment Variable

اول حاجه لازم تفتكرها كل terminal لها ال shell بتاعتها 


![[Environment Variables Chalkboard Diagram.png]]

![[Pasted image 20261224143918.png]]


![[Pasted image 20261224143957.png]]

![[Pasted image 20261224144018.png]]

![[Pasted image 20261224144039.png]]

![[Pasted image 20261224144113.png]]


![[Pasted image 20261224144155.png]]

لو عايز اسيب space 
```

Hello=" 257"
```

كده عادي 

الاحسن انك تخلي ال global دائما capital 

ال  fork دي بتعمل create ل child  process 

ال  execv  دي بتغير الكود بتاع ال child process  في ال  .text  من ال parent code الى ال  child code بمعنى لو انا فاتح  shell دي كده process لو قلت ls كده هيعمل process جديدة لل  ls الكود في ال  text. بتاع ال ls هيكون الاول هو نفسه كود ال shell لكن ال exev هتغيره هتخليه كود ال  ls 


![[Linux Shell Process Flow and Export Timing.png]]

![[Pasted image 20261224152237.png]]

ال **fork():** تنشئ Child Process تبدأ كنسخة من الـ Parent Process، ويكون لها PID مختلف.

ال **execv():** تستبدل البرنامج الموجود داخل الـ Child Process بالبرنامج المطلوب تشغيله، مع الاحتفاظ بنفس الـ PID.

إذن الـ Child يبدأ كـ Shell، ثم يتحول إلى برنامج `ls` باستخدام `execv()`.

وده بالضبط المقصود من المربع الأصفر في الصورة.

![[Pasted image 20261224153250.png]]

عند تنفيذ `execv()` يتم استبدال الـ Process Image بالبرنامج الجديد، وتنتقل إليه متغيرات البيئة المُصدَّرة من الـ Shell، وليس المتغيرات المحلية غير المُصدَّرة.

**إذن الجزء الخاص بتخصيص ذاكرة إضافية صحيح، لكن نسخ ذاكرة العملية مرتبط بـ** `fork()`**، وتوريث متغيرات البيئة للبرنامج الجديد مرتبط بالـ** `export` **والـ** `execv()`**، وليس بـ** `mmap()` **نفسها.**


![[Neon Chalkboard Export Process Guide.png]]

الفكرة بقى من هنا عايز اول process تتعمل في ال linux احط فيها كل ال export بتاعتي علشان تبان على كل ال process  

![[Chalkboard Environment Flow_ ELF Process.png]]

ال systemd بتكون اول process تتعمل 

هديك file تكتب فيه كل ال export اللي انت عايزها 

لازم اعمل restart بعد ما اضيف ال export بتاعتي علشان انا كده ضفت ال  export بعد ما ال process اتعملت 

أمر `printenv` في Linux اختصار لـ **Print Environment Variables**، ووظيفته عرض متغيرات البيئة (Environment Variables) وقيمها.

![[Pasted image 20261224161046.png]]

![[Pasted image 20261224161059.png]]

![[Pasted image 20261224161117.png]]

![[Pasted image 20261224161207.png]]


## 2-Path 
![[PATH Troubleshooting_ Command Not Found.png]]

لو ال ls مش موجود جوه ال  path هيقلك command not found 

في الحقيقة ال  bash  هو اللي بيروح يدور ويدي ال  kernel ال  path كامل 

اللي بيعمل parsing هو ال shell  

هو بيدور بالترتيب اللي مكتوب في ال  path 

![[Pasted image 20261224162740.png]]

![[Pasted image 20261224162756.png]]

![[Pasted image 20261224162850.png]]

.......
![[Pasted image 20261224192618.png]]

.....
.....

![[Pasted image 20261224192638.png]]

.....
.....

![[Pasted image 20261224192729.png]]

ال bash بتخليني اعمل shell جوه  shell 

اكتب امر ps علشان تعرف ال shells اللي عندك 

![[Pasted image 20261224193036.png]]

كده بقول اي حاجة فيها : خليها \n   

ال  tr دي بتدل على translator

![[Pasted image 20261224193204.png]]

ده كده file شايل نفس الحاجات اللي جوه ال  variable path 

ال systemd هو اللي هيعمل update للملف ده لو غيرته وعملت restart 

![[Pasted image 20261224193543.png]]

![[Pasted image 20261224193555.png]]

![[Pasted image 20261224193606.png]]

![[Pasted image 20261224193851.png]]

اللي طبع الكلام ده هو ال bash 

مع  انه  external command هو عارف by default هو مكانه هنا 

![[Pasted image 20261224194534.png]]

الtest.sh بتعمل echo $HELLO 

![[Pasted image 20261224194614.png]]

![[Pasted image 20261224194634.png]]

![[Pasted image 20261224194714.png]]

![[Pasted image 20261224194723.png]]

![[Pasted image 20261224194944.png]]

![[Pasted image 20261224195010.png]]



