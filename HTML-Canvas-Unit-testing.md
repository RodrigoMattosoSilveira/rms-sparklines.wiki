# Introduction

This document discusses an  HTML Canvas Unit testing validation strategy.

# The problem

The main strategy to validate HTML DOM rendering consists of rendering the DOM, using tools to access the DOM, and ensuring that the rendered content matches the expected content.

In order to compare the content of an HTML canvas with the expected content, image diffs, image recognition, or something more complex with image or SVG exports of the canvas is required.  This mechanism requires saving lots of large images to use for comparison later and did not seem scalable.

An alternative is recording the drawing commands used to render an HTML canvas and compare them with the same used by the software under test, as supported by the Canteen tool. Saving lots of drawing sequences to use for comparison later did not seem scalable either.

I decided to search for a simpler and less expensive mechanism based on the HTML canvas image fingerprint and use it to compare with the fingerprint of the HTML canvas under test. Saving images fingerprints seems a lot simpler than large images or drawing sequences.

The solution

I’ll use a simple [Angular application](https://github.com/RodrigoMattosoSilveira/canvasTesting) to help me explain the method and the following script.

## Create an Angular application

````bash
$ ng new canvasTesting
$ $ git remote add origin git@github.com:RodrigoMattosoSilveira/canvasTesting.git
$ git push -u origin master
````

* Created the canvasTesting repository;
* Created the canvasTesting Angular application;
* Committed the canvasTesting application

## Unit tests work on an HTML h1 element
Note how the test reaches inside the H1 element to retrieve its content:
````typescript
 // ...
  it('should render title in a h1 tag', () => {
    const fixture = TestBed.createComponent(AppComponent);
    fixture.detectChanges();
    const compiled = fixture.debugElement.nativeElement;
    expect(compiled.querySelector('h1').textContent).toContain('Welcome to canvasTesting!');
  });
// ...
````
`src/app/app.component.spec.ts`

The test runs, this is the third of three tests and is successful. Quite simple!
````bash
$ ng test
 11% building 11/11 modules 0 active21 06 2019 07:34:01.674:WARN [karma]: No captured browser, open http://localhost:9877/
21 06 2019 07:34:01.683:INFO [karma-server]: Karma v4.0.1 server started at http://0.0.0.0:9877/
21 06 2019 07:34:01.683:INFO [launcher]: Launching browsers Chrome with concurrency unlimited
21 06 2019 07:34:01.691:INFO [launcher]: Starting browser Chrome
21 06 2019 07:34:09.373:WARN [karma]: No captured browser, open http://localhost:9877/
21 06 2019 07:34:09.662:INFO [Chrome 75.0.3770 (Mac OS X 10.14.5)]: Connected on socket 1nDQyttCC03XwsAnAAAA with id 6514836
Chrome 75.0.3770 (Mac OS X 10.14.5): Executed 3 of 3 SUCCESS (0.386 secs / 0.351 secs)
TOTAL: 3 SUCCESS
TOTAL: 3 SUCCESS
````

## Add a canvas tag with some simple drawings
Added a canvas element to the template
````html
<div style="text-align:center">
  <h1>
    Welcome to {{ title }}!
  </h1>
</div>
<canvas #myCanvas width="200" height="100"></canvas>
````

Rendered a canvas with two elements: a Hello World message, and b) a circle
````typescript
// ...
   ngAfterViewInit() {
      this.canvasEl = this.myCanvas.nativeElement
      this.ctx = this.canvasEl.getContext('2d');
      this.ctx.font = "30px Arial";
      this.ctx.strokeText("Hello World", 10, 50);
      this.ctx.beginPath();
      this.ctx.arc(95, 50, 40, 0, 2 * Math.PI);
      this.ctx.stroke();
   }
// ...
````

This is the result

## Validate the canvas rendering using fingerprint

Approach:

* We refactor the expected fingerprint to match the actual fingerprint;
* The tests now pass!
* We change the canvas image, by adding a single dot to the center of the canvas;
* The test now fails!

Add the MD5 implementation for typescript; this library also includes tools for hashing a file or blob, among other things
````bash
npm i ts-md5
````

Write test

Initialize the `expected fingerprint` as a blank string
````typescript
// ...
const MYCANVAS_FINGERPRINT = "";
// ...
````
`src/app/app.component.spec.ts`

Initialize the test environment so that we can access the canvas
````typescript
// ...
   beforeEach(() => {
      fixture = TestBed.createComponent(AppComponent);
      component = fixture.componentInstance;
      fixture.detectChanges();
      canvasEl = fixture.nativeElement.querySelector('canvas');
      canvasCtx = component.ctx;
   });
// ...
````
`src/app/app.component.spec.ts`

Write the test, it will fail the first time
````typescript
// ...
   describe('Canvas', () => {
      it('succeed drawing with original drawing', () => {
         // draw canvas image
         component.ngAfterViewInit();

         // compute fingerprint and compare ... it should fail first and then pass
         let imageData = canvasCtx.getImageData(0, 0, canvasEl.width, canvasEl.height)
         let figerPrint = Md5.hashStr(imageData.data.toString());
         expect(figerPrint).toBe(MYCANVAS_FINGERPRINT);
      });
   });
// ...
````
`src/app/app.component.spec.ts`

The test fails but yields the expected fingerprint
````bash
// ...
Chrome 75.0.3770 (Mac OS X 10.14.5) AppComponent Canvas succeed drawing with original drawing FAILED
	Expected 'bebce8b08f55921c935093d2d3e5f508' to be ''.
// ...
````

Refactor the expected fingerprint to match the actual fingerprint
````typescript
// ...
const MYCANVAS_FINGERPRINT = "bebce8b08f55921c935093d2d3e5f508";
//..````
`src/app/app.component.spec.ts`

And now the test passes
````bash
Chrome 75.0.3770 (Mac OS X 10.14.5): Executed 4 of 4 SUCCESS (0.324 secs / 0.303 secs)
TOTAL: 4 SUCCESS
````

## Add a test to detect canvas changes
Add a dot in the middle of the canvas and notice how the fingerprints are not the same:
````typescript
// ...
      it('detect a fingerprint change with a minor canvas change', () => {
         // draw canvas image
         component.ngAfterViewInit();

         // draw a dot in the middle of the canvas
         canvasCtx.fillRect(100,50,1,1); // fill in the pixel at (10,10)

         // compute fingerprint and compare ... it should fail
         let imageData = canvasCtx.getImageData(0, 0, canvasEl.width, canvasEl.height)
         let figerPrint = Md5.hashStr(imageData.data.toString());
         expect(figerPrint).not.toBe(MYCANVAS_FINGERPRINT);
      });
// ...
`src/app/app.component.spec.ts`

````text
Expected fingerprint:bebce8b08f55921c935093d2d3e5f508
Actual fingerprint:  0975317188d2eb5bafc06f3e4eb73928
````
