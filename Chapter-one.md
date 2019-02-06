# Create a new application
In chapter one the commands for creating and starting a web application are:


```
C:\Sites> rails new tickets

C:\Sites> cd tickets

C:\Sites\tickets> rails s
```

Open the browser and type localhost:3000 on the address box (do not close the command prompt window (console))

The result should look something like:
![Rails Default Welcome Page](https://github.com/scman1/HFRoRExercises/blob/master/Chapter01/images/RoRC01E01B01.png)
Notice that the command window shows the calls to the server:
![Console Results first run](https://github.com/scman1/HFRoRExercises/blob/master/Chapter01/images/RoRC01E01C01.png)
The next commands are used to create the tickets class and the corresponding database table to hold the data

```
C:\Sites\tickets>rails g scaffold ticket name:string seat_id_seq:string address:text price_paid:decimal email_address:string

C:\Sites\tickets>rake db:migrate
```
