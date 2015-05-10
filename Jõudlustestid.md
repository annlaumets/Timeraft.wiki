<h3 align="center">JÕUDLUSTESTID</h3>
Jõudlustestid on tehtud nii, et pealehelt laetakse kõik elemendid. Seejärel logitakse sisse. Seejärel avatakse "board". Vaadatakse taski infot. Laetakse board uuesti ja siis logitakse välja. Aega kulub palju sellepärast, et testid tehti chrome "recordimise järgi", aga samas probleeme on boardide/taskide laadimisega. 

![](http://i.imgur.com/WQjBms5.png)

Antud joonisel on näha, et kasutajate arvu kasvades ei suurene lehekülgede laadimise aeg. Samas on see kogu aeg keskmiselt 20 sekundit, mis pole kõige ideaalsem tulemus. 
***

![](http://i.imgur.com/0T6yzpP.png)

Siin joonisel on näha, et kasutajate ja päringute arvu kasvades tõuseb ka ülekandekiirus. 
***

![](http://i.imgur.com/uq7iow7.png)

See ka mingi graaf. Näha on mingit aega.

***

![](http://i.imgur.com/cc7OPlA.png)

Siin joonisel on ka midagi näha - igasuguseid aegu ja asju. Põhimõtteliselt lühidalt - boardid 2,7,4,8,5 on kõige aeglasemad. Need ongi 2- boardide laadimine, 4- polling ja mingi taski näitamine, 5- on ka mingi polling, 7- laeb boarde ja 8 on logi välja. Põhimõtteliselt võib järeldada, et polling teeb aeglaseks ja algne andmete laadimine teeb aeglaseks. 

***

![](http://i.imgur.com/UvnaY2n.png)

Korduste õnnestumine on 100 %.
***

![](http://i.imgur.com/N51nZAn.png)

Seda tegelikult polegi vaja, seal üleval on ka selline graaf.

***

![](http://i.imgur.com/FEYnS1J.png)

Korduste ebaõnnestumised puudusid