In this Project we developed a Responsive and Interactive MEAN stack application for a Case Tracking System.
* ## Step 1: we used Angular and Bootstrap to create a Responsive and Interactive Front-end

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



![](https://github.com/vladi7/Web-Project-Exam/blob/master/Documentation/output1.JPG)

### Cases Page

![](https://github.com/vladi7/Web-Project-Exam/blob/master/Documentation/output2.JPG)


* **Step 2. we created a database with Firebase. Firebase gives us a complete solution for backend and a real time Database**
* **step 3. we used two external APIs......**
* **step 4. It should establish clear communication between client and server, modules, services, etc.**

 

