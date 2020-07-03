Please consult the README for the whole project to understand how to install and run the project

Note that the project has two parts: The main project and the rest server. The database with cases and documents is stored on the main server. The actual files(any type of files) are stored in firestorage on the main project. This is done to keep the actual files closer to the system and don't transmit them from another project such as rest API


In this project we developed a Responsive and Interactive MEAN stack application for a Case Tracking System.
1. We used Angular and Bootstrap to create a Responsive and Interactive Front-End
1. We created a database with Firebase. Firebase gives us a complete solution for backend and a real time Database as well as datastorage
1. We used many external APIs......
1. It should establish clear communication between client and server, modules, services, etc.

You may find the report here: https://github.com/vladi7/Web-Project-Exam/blob/master/Documentation/Case%20Tracking%20System%20with%20Access%20ControlRevised.pdf

## Step 1: we used Angular and Bootstrap to create a Responsive and Interactive Front-end

### Dashboard page
```html
<!--header section-->
<div class="container-fluid">

<div class="container-fluid">
<section id="header">
   <app-header></app-header>
</section>

<!--content section-->
<section id="content">
  <app-profile></app-profile>
   <router-outlet></router-outlet>
</section>

<!--footer section-->
<footer id="footer">
  <p>© Copyright 2020--CSEE 5590: Web and Mobile Programming</p>
</footer>
</div>
</div>
```

```ts
import { Component, OnInit } from '@angular/core';
import { AuthService } from '../../shared/services/auth.service';

@Component({
  selector: 'app-dashboard',
  templateUrl: './dashboard.component.html',
  styleUrls: ['./dashboard.component.css']
})
export class DashboardComponent implements OnInit {

  constructor(    public authService: AuthService,
  ) { }

  ngOnInit(): void {
  }

}

```

![](https://github.com/vladi7/Web-Project-Exam/blob/master/Documentation/sign.JPG)

![](https://github.com/vladi7/Web-Project-Exam/blob/master/Documentation/output1.JPG)

### Caselist Page

```ts
caselist.service.ts

import { Injectable } from '@angular/core';
import {HttpClient} from '@angular/common/http';

@Injectable({
  providedIn: 'root'
})
export class CaselistService {

  constructor(private httpClient: HttpClient) { }

  getAllCasesForAUser(){
    return this.httpClient.get<any>('/https://rest-service-case-tracking.firebaseapp.com/api/v1/cases/');
  }



}
```

```ts

caselist.component.ts

import {Component, ElementRef, OnInit, ViewChild} from '@angular/core';
import { AuthService } from '../../shared/services/auth.service';
import {CaselistService} from './caselist.service';
import { Router, ActivatedRoute, ParamMap } from '@angular/router';

@Component({
  selector: 'app-caselist',
  templateUrl: './caselist.component.html',
  styleUrls: ['./caselist.component.css']
})

export class CaselistComponent implements OnInit {
  @ViewChild('user') user: ElementRef;
  caseList = [];
  newData = [];
  list;
  errors;
  currentUserEmail;
  constructor(public authService: AuthService, private caselistService: CaselistService, private router: Router) {
    this.currentUserEmail = this.authService.getUserData;
    this.caselistService.getAllCasesForAUser().subscribe((result: any) => {
        this.caseList = Object.keys(result).map(keyForHits => {
          return{
            name: result[keyForHits].data.name, manager: result[keyForHits].data.manager, COI: result[keyForHits].data.COI, usersWithCOI: result[keyForHits].data.usersWithCOI
          };
        });

        this.caseList = this.filterData(this.caseList);

      }, error => {
        this.errors = 'Error when submitting request. Check your input. Also, you might need to wait since the api calls are limited.';
      }
    );
  }

  ngOnInit(): void {
  }

  filterData(data){
    this.newData = [];
    for (let i = 0; i < data.length; i++) {
      let users = [];
      users = data[i].usersWithCOI;
      console.log("Users from filter" + users);
      if(users !== undefined){
        if (data[i].manager === this.currentUserEmail && !users.includes(this.currentUserEmail)){
          this.newData.push(data[i]);
        }
      }}
    return this.newData;
      }

log(value) {
    console.log(value);
}
refresh(){
  this.currentUserEmail = this.authService.getUserData;

  this.caselistService.getAllCasesForAUser().subscribe((result: any) => {
      this.caseList = Object.keys(result).map(keyForHits => {
        return{
          name: result[keyForHits].data.name, manager: result[keyForHits].data.manager
        };
      });

      this.caseList = this.filterData(this.caseList);
    }, error => {
      this.errors = 'Error when submitting request. Check your input. Also, you might need to wait since the api calls are limited.';
    }
  );
}
}

```

![](https://github.com/vladi7/Web-Project-Exam/blob/master/Documentation/output2.JPG)

![](https://github.com/vladi7/Web-Project-Exam/blob/master/Documentation/delete.JPG)

![](https://github.com/vladi7/Web-Project-Exam/blob/master/Documentation/upload.JPG)




## Step 2. we created a database with Firebase. <br>
### Why firebase?
* Firebase gives us a complete solution for backend and a real time Database. It is a Backend-as-a-Service (Baas). 
* It gives developers tools and services to develop quality apps, grow their user base. 
* It is built on Google’s infrastructure. 
* Firebase is grouped as a NoSQL database program, data stored in JSON-like documents.

## step 3. we used external APIs. a clear communication between client and server, modules, services, etc.are established

### API to get all the cases for a specific user 

```ts
import { Injectable } from '@angular/core';
import {HttpClient} from '@angular/common/http';

@Injectable({
  providedIn: 'root'
})
export class CaselistService {

  constructor(private httpClient: HttpClient) { }

  getAllCasesForAUser(){
    return this.httpClient.get<any>('https://cors-anywhere.herokuapp.com/https://rest-service-case-tracking.firebaseapp.com/api/v1/cases/');
  }

}
  }

```

### API to get all the files

```ts
export class FilelistService {

  constructor(private httpClient: HttpClient, private router: Router, public authService: AuthService) { }
  getAllDocumentsForACase(caseName){
    return this.httpClient.get<any>('https://cors-anywhere.herokuapp.com/https://rest-service-case-tracking.firebaseapp.com/api/v1/document/' + caseName);
  }

  deleteCase (id) {
    return this.httpClient.delete<any>('https://cors-anywhere.herokuapp.com/https://rest-service-case-tracking.firebaseapp.com/api/v1/cases/' + id);
  }

  deleteDocumentsForTheCase(id){
    return this.httpClient.delete<any>('https://cors-anywhere.herokuapp.com/https://rest-service-case-tracking.firebaseapp.com/api/v1/documents/' + id);

  }

  deleteFile(DocumentID, id){
    this.httpClient.get<any>('https://cors-anywhere.herokuapp.com/https://rest-service-case-tracking.firebaseapp.com/api/v1/document/' + DocumentID).subscribe((result: any) => {
        let filelist = [];
        filelist = result.data.urls;
        filelist = this.filterData(filelist, id);
        this.httpClient.post<any>('https://cors-anywhere.herokuapp.com/https://rest-service-case-tracking.firebaseapp.com/api/v1/document/', {DocumentID, urls : filelist }).subscribe((result2: any) => {
          console.log(result2);
        });
      }, error => {
        console.log(error);
      }
    );
  }
  filterData(data, urltodelete){
    let newData = [];
    for (let i = 0; i < data.length; i++) {
      if (data[i].filename !== urltodelete){
        newData.push(data[i]);
      }
    }
    return newData;
  }
  handleOtherCases(id){
    let currentUserEmail = this.authService.getUserData;
    this.httpClient.get<any>('https://cors-anywhere.herokuapp.com/https://rest-service-case-tracking.firebaseapp.com/api/v1/cases/' + id).subscribe((result: any) => {

      const COIlist = result.data.COI;
        for (let caseName of COIlist){
          this.httpClient.get<any>('https://cors-anywhere.herokuapp.com/https://rest-service-case-tracking.firebaseapp.com/api/v1/cases/' + caseName).subscribe((result2: any) => {

            let name = result2.data.name;
            let manager = result2.data.manager;
            let date = result2.data.date;
            let COI = result2.data.COI;
            let usersWithCOI = [];
            if (result2.data.usersWithCOI !== null && result2.data.usersWithCOI !== undefined){
              usersWithCOI = result2.data.usersWithCOI;
              if (!usersWithCOI.includes(currentUserEmail)){
                usersWithCOI.push(currentUserEmail);
              }
            }
            else {
              usersWithCOI.push(currentUserEmail);
            }
            this.httpClient.post<any>('https://cors-anywhere.herokuapp.com/https://rest-service-case-tracking.firebaseapp.com/api/v1/case/', {name, manager, date, COI, usersWithCOI })
              .subscribe((result3: any) => {
                console.log(result3);
              }, error => {
                console.log(error);
              });
            // filelist = this.filterData(filelist, id);
            // this.httpClient.post<any>('https://cors-anywhere.herokuapp.com/https://rest-service-case-tracking.firebaseapp.com/api/v1/document/', {DocumentID, urls : filelist }).subscribe((result2: any) => {
            //   console.log(result2);
            // });
          }, error => {
            console.log(error);
          });
        }
      }, error => {
        console.log(error);
      }
    );
  }
}

```

## Conflict of interests Handling, when the file is accessed, then we add emails to the cases without that file.

```
 //handling of COI
  handleOtherCases(id){
    let currentUserEmail = this.authService.getUserData;
    this.httpClient.get<any>('https://rest-service-case-tracking.firebaseapp.com/api/v1/cases/' + id).subscribe((result: any) => {

      const COIlist = result.data.COI;
        for (let caseName of COIlist){
          this.httpClient.get<any>('https://rest-service-case-tracking.firebaseapp.com/api/v1/cases/' + caseName).subscribe((result2: any) => {

            let name = result2.data.name;
            let manager = result2.data.manager;
            let date = result2.data.date;
            let COI = result2.data.COI;
            let usersWithCOI = [];
            if (result2.data.usersWithCOI !== null && result2.data.usersWithCOI !== undefined){
              usersWithCOI = result2.data.usersWithCOI;
              if (!usersWithCOI.includes(currentUserEmail)){
                usersWithCOI.push(currentUserEmail);
              }
            }
            else {
              usersWithCOI.push(currentUserEmail);
            }
            this.httpClient.post<any>('https://rest-service-case-tracking.firebaseapp.com/api/v1/case/', {name, manager, date, COI, usersWithCOI })
              .subscribe((result3: any) => {
                console.log(result3);
              }, error => {
                console.log(error);
              });
          }, error => {
            console.log(error);
          });
        }
      }, error => {
        console.log(error);
      }
    );
  }

```

![](https://github.com/vladi7/Web-Project-Exam/blob/master/Documentation/conflict.JPG)

 

