
---

## 1-Operating System

![[Pasted image 20261213002537.png]]

![[Pasted image 20261213002631.png]]

![[Pasted image 20261213002705.png]]

هدف ال UNIX الاساسي انه كان عايز يعزل المستخدم عن ال H.W

يكتب بال C وهو ملوش دعوة بال H.W

![[Pasted image 20261213002908.png]]

اللي بيكلم ال H.W هو ال Kernel ال user مش لازم يكون فاهم ال H.W بس لازم يكون فاهم ال architecture بتاع ال CPU 

![[Pasted image 20261213003213.png]]

لازم ال DRAM تكون موجودة عندك علشان ال MPU يعرف يشتغل اصلا ![[Pasted image 20261213003324.png]]

ال kernel هو اللي بيكلم ال H.W الموجود جولين ال MPU هو المسؤول عنهم ال USER ملوش دعوة بيهم 

![[Pasted image 20261213003418.png]]

ال kernel بيكون عارف ال user لكن العكس مش بيحصل 

بس بيعرف يوصله 

علشان يطبقوا الفكرة دي احتاجوا فكرة ال server/clients  

![[Pasted image 20261213003638.png]]

![[Pasted image 20261213003646.png]]

ال client علشان يكلم ال kernel بيحتاج ال system call 

![[Pasted image 20261213003830.png]]

![[Pasted image 20261213003910.png]]

![[Pasted image 20261213003929.png]]

![[Pasted image 20261213004215.png]]

## 2-history of linux

![[Pasted image 20261213004711.png]]

![[Pasted image 20261213004832.png]]

هو عايز يعمل provide للlayer اللي فوق شوية APIs علشان تستخدم ال linux بتاعه 

![[Pasted image 20261213004936.png]]

![[Pasted image 20261213005044.png]]

عمل API وحده بتكلم كذا MCAL على حسب انا باعت ليها ايه 

ال kernel هو عبارة عن gateway بينك وبين ال H.W 

## 3-GNU 

![[Pasted image 20261213005750.png]]

ال GNU هو اللي عمل ال gcc 

![[Pasted image 20261213005822.png]]

الفكرة الاساسية انا عايز اعمل compiler اعمل compile ل applications تروح تشتغل على  ال kernel 

![[Pasted image 20261213010022.png]]

ال application لما اعمله compiler يمكن يطلع وحده من الاتنين دول يا bare-metal فقط او  assembly & system call 

![[Pasted image 20261213010138.png]]

![[Pasted image 20261213162814.png]]

مين اللي هيحول من ال c لل elf file 

![[Pasted image 20261213162846.png]]

هو كتب ال compiler من الاخر 


![[Pasted image 20261213163055.png]]


![[Pasted image 20261213163209.png]]

الحاجات اللي في الشمال دي عملها GNU 

![[Pasted image 20261213163236.png]]

ال UNIX كانت closed source  

هيا شبها لكن implementation مختلف 

## 4-Linux / GNU


![[Pasted image 20261213163446.png]]


![[Pasted image 20261213163610.png]]

ال system call دي بتكلم ال kernel 


![[Pasted image 20261213163657.png]]


مش عايز اسامي ال APIs بتاعت ال system call تكون مختلفه 

![[Pasted image 20261213163745.png]]

هيكون عندي كذا OS ليهم نفس ال interface 



![[Pasted image 20261213163826.png]]

![[Pasted image 20261213164026.png]]

![[Pasted image 20261213164416.png]]

![[Pasted image 20261213164449.png]]

![[Pasted image 20261213164639.png]]

![[Pasted image 20261213183716.png]]


يعني أنت كمبرمج بتستدعي `read()`، ومش مطلوب منك تعرف الـ Kernel بيقدم الخدمة دي إزاي داخليًا.

حتى إن بعض الـ POSIX APIs ممكن تتنفذ بالكامل داخل الـ Library من غير ما تحتاج System Call أصلًا.

**احفظ القاعدة دي:**

- API → Standardized by POSIX.
    
- System Call Interface → OS dependent.
    
- Internal Implementation → Kernel dependent.
    

وده اللي بيحقق مفهوم الـ **Source Code Portability**.

ال **POSIX** هو Standard بيحدد مجموعة من الـ APIs اللي لازم تكون موحدة بين أنظمة التشغيل المتوافقة معاه، لكن الـ **System Calls** اللي بتستخدمها الـ APIs دي ممكن تختلف من Kernel للتاني.

أيوه بالضبط. **الـ API ثابتة، لكن الـ Implementation بتاعها ممكن يختلف من نظام تشغيل للتاني.**


![[Pasted image 20261213165535.png]]

![[Pasted image 20261213172440.png]]

الرسمة دي بتحاول توضح إزاي نظام **GNU/Linux** يقدر يشتغل على أنواع مختلفة من الـ Hardware، بدل ما يكون مرتبط ببروسيسور أو جهاز معين.

![[Pasted image 20261213172626.png]]

![[Pasted image 20261213172712.png]]

![[Pasted image 20261213172727.png]]

![[Pasted image 20261213174157.png]]

![[Pasted image 20261213174248.png]]

![[Pasted image 20261213174453.png]]

![[Pasted image 20261213174511.png]]

![[Pasted image 20261213174531.png]]

![[Pasted image 20261213174559.png]]

![[Pasted image 20261213174830.png]]

## 5-C Standard Library

دي مختلفة عن ال POSIX 

![[Pasted image 20261213175213.png]]

ايه الفرق بينهم 

![[Pasted image 20261213175322.png]]


![[Pasted image 20261213175401.png]]

![[Pasted image 20261213175449.png]]

![[Pasted image 20261213175539.png]]

![[Pasted image 20261213175620.png]]

![[Pasted image 20261213175924.png]]

![[Pasted image 20261213180040.png]]

بص، علشان تفهم الرسمة دي لازم تعرف إن **الـ libc مش إجبارية علشان الـ Application يتواصل مع الـ Kernel، لكنها بتسهّل عملية التواصل دي جدًا.**

عندك طريقتين للتعامل مع الـ Kernel.


![[Pasted image 20261213180306.png]]

![[Pasted image 20261213180328.png]]

![[Pasted image 20261213180345.png]]

وبعد كده نفذت تعليمة `syscall` علشان تطلب الخدمة من الـ Kernel.

هنا أنت تخطيت الـ  libc تمامًا، لكنك لم تتخطَّ آلية الـ System Call.

![[Pasted image 20261213180450.png]]

![[Pasted image 20261213180513.png]]

**الخلاصة اللي تثبتها في دماغك:**

الـ libc نفسها موجودة في الـ **User Space**، وبتقوم بدورين أساسيين: توفير Functions جاهزة للمبرمج، وتسهيل طلب الخدمات من الـ Kernel عند الحاجة.

لكن الـ **System Call هي الآلية اللي بتسمح للبرنامج بطلب خدمات الـ Kernel**، سواء استخدمت libc أو نفذت الـ System Call بنفسك.

![[Pasted image 20261213180552.png]]

## 6-Open / Close Source

![[Pasted image 20261213180946.png]]

زمان لو معاك ال bin هتعرف تشغل اي حاجة 

![[Pasted image 20261213181025.png]]

![[Pasted image 20261213181120.png]]

![[Pasted image 20261213181401.png]]

![[Pasted image 20261213181646.png]]

![[Pasted image 20261213181700.png]]

![[Pasted image 20261213181835.png]]

 اي device driver موجود في ال Linux لازم يكون open source 
![[Pasted image 20261213182215.png]]


لو انا مش عارف اوصل لل finger print مثلا عن طريق ال address bus ممكن اوصله  ب USB واكمله عن طريقه 

KERNEL ---> USB --->Finger print 

![[Pasted image 20261213182413.png]]

اي app انت عامله build بال gcc لازم يكون open source 

![[Pasted image 20261213182541.png]]

 طريقة ال dynamic دي بتخليك تلعب على الموضوع ده 

## 7-What we will learn


![[Pasted image 20261213182708.png]]


## 8-Root File System

ال root ملوش علاقة بال root user 

![[Pasted image 20261213183010.png]]

![[Pasted image 20261213183048.png]]

![[Pasted image 20261213183147.png]]

![[Pasted image 20261213183245.png]]

![[Pasted image 20261213183307.png]]

هتلاقي جوة ال lib كمان ال python library لو عندك python 

![[Pasted image 20261213183404.png]]

![[Pasted image 20261213183434.png]]

![[Pasted image 20261213183453.png]]

![[Pasted image 20261213183516.png]]

ال boot فيه ال OS بتاعك 

![[Pasted image 20261213183535.png]]

![[Pasted image 20261213211025.png]]


ال include كده ولا كده بيعملها ال gcc 

![[Pasted image 20261213211228.png]]

لما تدخل driver جديد عندك على الجهاز هتلاقي انه اتعمله attach بقيت شايفه لوحده 


![[Pasted image 20261213211324.png]]


ملكش دعوة بال server دي خليها لل OS هو بيزبطها 

![[Pasted image 20261213211407.png]]

لو انت هتعمل attach بنفسك  هتستخدم ال mnt 

![[Pasted image 20261213211700.png]]

ال tmp ده هتحتاجه في ال android 

قصده هنا بال cold boot هو ال  reset 

الwarm boot لو انت في ال  sleep وقمت من ال sleep mode 

![[Pasted image 20261213211911.png]]


![[Pasted image 20261213211933.png]]

مكان بترمي فيه حاجاتها 

![[Pasted image 20261213212010.png]]

لو ال configuration محطوطه في خلال ال runtime وبعد ما اقفل هتختفي هتتحط في ال tmp هنا طيب لو هلاقيها بعد ال boot ده كده في ال etc 


![[Pasted image 20261213212505.png]]

لو ال device بتاعك مش موجود في ال dev كده ال kernel مش عارف ال device ده 

ال dev فيه الحاجات اللي ال user space يقدر يعملها access 

لو ال  kernel مش عايزك توصل لها زي ال RAM مثلا مش هيخليك توصل لها 

![[Pasted image 20261213212813.png]]



![[Pasted image 20261213213211.png]]


![[Pasted image 20261213213237.png]]

كل PIN تعتبر attribute جوه ال GPIO

ال sys هو عبارة عن attribute ال linux بيدهالك علشان ت control بيها ال device 


![[Pasted image 20261213213604.png]]


ال system information قصدة بيها زي ال CPU info & memory info & up time 
![[Pasted image 20261213213749.png]]

![[Pasted image 20261213214635.png]]

هو  هنا نور اللمبة بتاع ال Ethernet  

![[Pasted image 20261213214704.png]]

كده طفاها 


![[Pasted image 20261213214723.png]]



![[Pasted image 20261213215042.png]]

هما عبارة عن virtualization ال  linux بتاعك ب run ازاي

![[Pasted image 20261213220834.png]]

هتلاقي information لل process في ال proc ولازم ال Linux يقوم علشان تلاقي المعلومات دي 


![[Pasted image 20261213220923.png]]

كل ما تعمل process  ال size بتاعهم بيزيد 

معظم الحاجات في ال proc بتكون read حاجات بسيطة اوي اللي ممكن تعمل write 

![[Pasted image 20261213221323.png]]



## 9-Root File System Structure

![[Pasted image 20261213221428.png]]

ال search اسهل في ال  linux 


## 10-User Interface


![[Pasted image 20261213221737.png]]

لما تجي تكتب حاجة بتتحط في ال buffer ال tty  ده buffer 

![[Pasted image 20261213222117.png]]



