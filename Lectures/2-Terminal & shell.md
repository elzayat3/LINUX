
---

## 1-Recap

![[Pasted image 20261213223230.png]]

![[Pasted image 20261213223319.png]]

![[Pasted image 20261213223424.png]]

![[Pasted image 20261213223524.png]]

![[Pasted image 20261213223632.png]]

![[Pasted image 20261213223803.png]]

![[Pasted image 20261213223920.png]]

![[Pasted image 20261213224104.png]]


انت هتغير ال compiler مش هتغير الكود 

![[Pasted image 20261213225628.png]]

يعني عندك نفس الـ Linux Source Code، لكن أثناء الـ Build بتختار الأجزاء المناسبة للبوردة اللي هتشتغل عليها.

**فهمك النهائي صحيح:**

- ال**GNU:** محتاج Compiler يولّد Machine Code مناسب للـ CPU Architecture.
    
- ال **Linux Kernel:** محتاج كود يدعم الـ CPU Architecture وكود يدعم الـ Hardware والـ Peripherals، بالإضافة إلى Compiler مناسب لترجمة الـ Kernel نفسه.


وعشان كده ممكن يبقى عندك نفس إصدار Linux، لكن الـ **Kernel Binary** مختلف من بوردة للتانية

![[Pasted image 20261213225808.png]]

![[Pasted image 20261213225857.png]]

فأنت مش محتاج تكتب أو تعدّل كود الـ Kernel طالما الـ Architecture والـ Hardware مدعومين بالفعل.


![[Pasted image 20261213233818.png]]



## 2-Terminal


![[Pasted image 20261213234034.png]]

![[Pasted image 20261213234054.png]]

ال terminal هو الرسام اللي بيسر على ال console وهو بيرسم بياخد الحاجة يحطها على buffer 

![[Pasted image 20261213234150.png]]

![[Pasted image 20261213234223.png]]

مع ال enter يودي لل shell 

![[Pasted image 20261213234302.png]]

![[Pasted image 20261213234340.png]]

ممكن ازود ال tty براحتي 

![[Pasted image 20261213234403.png]]

 في Linux فيه **Terminal Device Driver**

 وفيه driver لل tty برضوا 
![[Pasted image 20261213234814.png]]

ال shell بيكون على طول في ال sleep mode بيشتغل اول ما ادوس على ال keyboard enter 

بيروح يعمل read لل tty 

![[Pasted image 20261213235003.png]]

![[Pasted image 20261213235154.png]]

الtty بقى عبارة  عن gateway بينك وبين الterminal 


![[Pasted image 20261213235308.png]]

لحد دلوقت الshell مدخلش في الحوار ده لسه في الtty 

![[Pasted image 20261213235415.png]]

كده ال shell دخل 

![[Pasted image 20261213235455.png]]

انا كدة قفلت انه الtty يبعت لل terminal 

![[Pasted image 20261213235544.png]]


![[Pasted image 20261213235716.png]]

![[Pasted image 20261214000002.png]]

![[Pasted image 20261214000041.png]]

![[Pasted image 20261214000059.png]]

دي الطريقة القديمة 

دلوقت الGUI دخل وغير الدنيا تماما 

![[Pasted image 20261214000205.png]]


لانه انت لما بتكلم ال FRAME BUFFER كانك بتكلم ال CONSOLE 

![[Pasted image 20261214000424.png]]

في الGUI ممكن يكون عندي اكتر من حد بيرسم في نفس الوقت يعني عندي اكتر من terminal 

ال frame buffer بيتكلم مع الشاشة الاساسية 

![[Pasted image 20261214000622.png]]

ال display manager ده عبارة عن middle ware layer يعني حد بيوصل رسالة بيحدد انا هكتب في اي terminal بالظبط وبياخد من ال physical buffer 

هنا بعتبر server وكذا terminal بتعمل connect عليه 

![[Pasted image 20261214001033.png]]

أهم نقطة هنا إن الـ PTS مش بديل عن الـ TTY Subsystem، لكنه جزء منه.

افترض إنك فاتح 3 Terminal Windows على Ubuntu.

كل Terminal في الحالة المعتادة بيطلب من الـ Kernel إنشاء **PTY (Pseudo Terminal)** خاص بيه، وكل PTY ليه طرفين:

- ال **Master:** بيتعامل معاه برنامج الـ Terminal.
    
- ال **Slave (PTS):** بيتعامل معاه الـ Shell زي Bash.

![[Pasted image 20261214001957.png]]

![[Pasted image 20261214012108.png]]

![[Pasted image 20261214012150.png]]

ال tty دي physical buffer وال pts  دي virtual buffer 


![[Pasted image 20261214012437.png]]

دي كلها عبارة عن system calls 

![[Pasted image 20261214012611.png]]

![[Pasted image 20261214012619.png]]

![[Pasted image 20261214012759.png]]

![[Pasted image 20261214013020.png]]

ال  external H.W  زي ال keyboard 

## 3-Shell


هيا المسؤوله عن التنفيذ 

![[Pasted image 20261216132240.png]]

ال shell بعتت لل kernel قالته يشغل ال ls

![[Pasted image 20261216132313.png]]

انت بعت من ال shell لقيت حاجه تانيه اشتغلت اللي هيا ال ls

ال shell هيا حاجة بتبعت request لل kernel علشان يشغل حاجات تانيه 

ال shell هو اللي بيروح يقول لل kernel شغلي الحاجات دي 

![[Pasted image 20261216132507.png]]

الshell عبارة عن مجموعة applications 

![[Pasted image 20261216132600.png]]

 ال bash ده عبارة عن code عادي 
![[Pasted image 20261216132831.png]]


علشان ال bash يشتغل لازم اديله  input وبشكل اساسي بياخد ال  input بتاعه عن طريق ال tty 

![[Pasted image 20261216133027.png]]

![[Pasted image 20261216133057.png]]

لازم افهم لغة ال bash لو عايز اكتب bash script 

![[Pasted image 20261216133200.png]]

دي حاجة ه run داخل ال bash مش منتظر output على ال terminal 

كل shell لها لغه 

الbasic functionality  بتاعت اي shell 

![[Pasted image 20261216142310.png]]

الحاجات دي ملهاش علاقه بال Bash scripting دي عبارة عن stand alone command 

ال shell اللي بيعملها ليها implement هو ال  user 

وظيفة ال shell تعمل read من ال tty  وبعدها تقول للlinux  اعمل execute 

ال  tty مش هتبعت اي حاجة لل shell غير لما ندوس enter 

![[Pasted image 20261216144919.png]]


![[Pasted image 20261216145210.png]]

## 4-Linux Distributions

![[Pasted image 20261216145423.png]]

كل دول شغالين على نفس الkernel 

ال  POSIX متغيرتش هيا نفسها 

![[Pasted image 20261216145641.png]] 
ال DIS هيا عبارة عن شوية applications بتشتغل على ال Linux 

![[Pasted image 20261216145732.png]]

ال design نفسه اللي بيرسم هو ال display manager 

![[Pasted image 20261216145834.png]]

![[Pasted image 20261216145902.png]]

 ال store ده تبع Debian

  ![[Pasted image 20261216150035.png]]

![[Pasted image 20261216150142.png]]


![[Pasted image 20261216150212.png]]

الSElinux  ده حاجة لل security بقى فيه layer تانيه جوه ال read -write -execute 


![[Pasted image 20261216150707.png]]

 ال tools دي موجودة عادي على ال Ubuntu بس لازم تنزلها وتعمل ليها compile

![[Pasted image 20261216151347.png]]


## 5-Intro Cmd Line

![[Pasted image 20261216151738.png]]


![[Pasted image 20261216151810.png]]

![[Pasted image 20261216151841.png]]

![[Pasted image 20261216151853.png]]

![[Pasted image 20261216151914.png]]

![[Pasted image 20261216152321.png]]

بص، فكرة الـ `man` في Linux بسيطة جدًا، وهي إنك **مش مطلوب منك تحفظ كل الـ Commands وكل الـ Options بتاعتها، لأن عندك Documentation جوه النظام نفسه تقدر ترجع لها وقت ما تحتاج.**

بيشرح:

- وظيفة الـ Command.
    
- طريقة كتابته (Syntax).
    
- الـ Options المتاحة.
    
- وظيفة كل Option.
    
- أمثلة ومعلومات إضافية في بعض الأحيان.
![[Pasted image 20261216152541.png]]

![[Pasted image 20261216152647.png]]

ال help  ده حاجة جوة ال bash نفسه هو عبارة عن command 

![[Pasted image 20261216152843.png]]

![[Pasted image 20261216152853.png]]

ال ls مش موجود جوة ال bash 

![[Pasted image 20261216153012.png]]

![[Pasted image 20261216153022.png]]

ال  --help هتشتغل معاك ليه ؟

![[Pasted image 20261216153133.png]]

ممكن تكون  -h  وتشتغل عادي 

ال   glib c عمل implementation لل API بتاع C standard library 

![[Pasted image 20261216153643.png]]

![[Pasted image 20261216153714.png]]

![[Pasted image 20261216153810.png]]

![[Pasted image 20261216153836.png]]

مفيش حاجة اسمها list file 

![[Pasted image 20261216153924.png]]

![[Pasted image 20261216153933.png]]

كده عادي 

![[Pasted image 20261216154140.png]]

ال  file هنا قصده بيها directory 

ال  linux بيشوف كل حاجه على انها directory 

![[Pasted image 20261216155847.png]]

![[Pasted image 20261216155950.png]]

![[Pasted image 20261216160031.png]]

![[Pasted image 20261216160055.png]]

![[Pasted image 20261216160127.png]]

![[Pasted image 20261216160141.png]]

 ال ~ دي هتحتاجها لو فيه relative path عموما لحد دلوقت استخدم ال cd بس 

![[Pasted image 20261216160317.png]]

![[Pasted image 20261216160326.png]]

![[Pasted image 20261216160347.png]]

![[Pasted image 20261216160412.png]]

![[Pasted image 20261216160452.png]]

![[Pasted image 20261216160506.png]]

![[Pasted image 20261216160521.png]]

وانت بتعمل copy  اعمل -i على طول 

![[Pasted image 20261216160724.png]]

![[Pasted image 20261216160748.png]]

![[Pasted image 20261216160803.png]]

![[Pasted image 20261216160848.png]]

![[Pasted image 20261216160913.png]]

![[Pasted image 20261216160923.png]]

![[Pasted image 20261216161004.png]]

 ال mv بتعمل reserved لل time

![[Pasted image 20261216161141.png]]

![[Pasted image 20261216161154.png]]

![[Pasted image 20261216161227.png]]

هتستخدم ال rm طول حياتك شغاله الاتنين 

![[Pasted image 20261216161313.png]]

اللي بيتمسح بيروح خلاص 

![[Pasted image 20261216161341.png]]

![[Pasted image 20261216161430.png]]



## 6-Manual commands Types

![[Pasted image 20261216161548.png]]

![[Pasted image 20261216161606.png]]

![[Pasted image 20261216161722.png]]

![[Pasted image 20261216161806.png]]

![[Pasted image 20261216161903.png]]

