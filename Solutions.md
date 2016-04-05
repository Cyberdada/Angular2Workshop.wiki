### Hangman  

--------------------------------------  
hangman.component.ts  
--------------------------------------  


```Typescript
import {Component, OnInit} from 'angular2/core';
import { WordService } from './word.service';

enum gameState { 
    Waiting, 
    Playing, 
    Lost, 
    Won };
    
const TotalMoves = 6;

@Component({
    selector: 'my-hangman',
    template: `  
```
```html
    <h3>Let's play {{title}}</h3>
    <div class="container bongo">
       <div *ngIf="currentGameState!=1">
           <button  class="btn btn-lg btn-primary btn-block" 
                (click)="startGame()" type="submit">Play</button>
       </div>
       <div class="smallpadd">
          <span *ngFor="#letter of incorrectLetters">{{letter}} </span>
       </div>
       <div>Moves Left : {{nrOfMoves}}</div>
       <div id="theWord" class="smallpadd">
          <span *ngFor="#letter of currentWord">
             <span *ngIf="letterCorrect(letter)">{{letter}}</span>
             <span *ngIf="!letterCorrect(letter)">_</span>
          </span>
       </div>
       <div id="Valid Letters"class="btn-group">
          <button *ngFor="#letter of validLetters" 
           [disabled]="hasBeenUsed(letter)||currentGameState!=1"  
          (click)="makeMove(letter)">{{letter}}</button>
        </div>
        <div *ngIf="currentGameState===2">You Lost.....</div>
        <div *ngIf="currentGameState === 3">You Won.....</div>
    </div>
  `,
```

```Typescript

    styles: [
        `
        .bongo { padding:200px;}
        .smallpadd {padding:20px;}
        :disabled {background-color:#aaaaaa;}

  `],
    providers: [WordService]
})



export class HangmanComponent implements OnInit {

    public title = 'Hangman';
    validLetters: Array<string> = 'abcdefghijklmnopqrstuvwxyz'.split('');
    correctLetters: Array<string>;
    incorrectLetters: Array<string>;
    currentWord: Array<string>;
    nrOfMoves: number;
    currentGameState: gameState;
    uniqueLetterCount:number;

    constructor(private wordService: WordService) { }

    ngOnInit() {
        this.currentGameState = gameState.Waiting;
        this.correctLetters = new Array<string>();
        this.incorrectLetters = new Array<string>();
    }

    letterCorrect(letter: string): boolean {
        return this.correctLetters.indexOf(letter) != -1;
    }
    hasBeenUsed(letter: string): boolean {
        return this.correctLetters.indexOf(letter) != -1 || this.incorrectLetters.indexOf(letter) != -1;
    }

    startGame() {
        this.currentGameState = gameState.Playing;
        this.nrOfMoves = TotalMoves;
        
        this.correctLetters = new Array<string>();
        this.incorrectLetters = new Array<string>();
        
        //TODO ! get word from wordservice
       // count uniqueLetters
       
        let word = this.wordService.getUnusedWord();
        this.uniqueLetterCount =this.countUniqueCharacters(word);
        this.currentWord = word.split('');      
}

    makeMove(letter: string) {
        //player has chosen a letter. What to do?

        if (this.currentWord.indexOf(letter) != -1) {
            this.correctLetters.push(letter);
        }
        else {
            this.incorrectLetters.push(letter);
            this.nrOfMoves--;
        }
        //And after that  
        this.validateGame();
    }

    validateGame() {
        // it aint over till its game over
        if (this.correctLetters.length ===  this.uniqueLetterCount) {
            this.currentGameState = gameState.Won;
        }

        if (this.nrOfMoves === 0) {
            this.currentGameState = gameState.Lost;
        }
    }
    

    countUniqueCharacters(s: string) {
        let countOfUniqueChars = s.length;
        for (let i = 0; i < s.length; i++) {
            if (i != s.indexOf(s[i])) {
                countOfUniqueChars--;
            }
        }
        return countOfUniqueChars;
    }

}
```


--------------------------------------  
App.Component.ts  
--------------------------------------  

```Typescript
import {Component, OnInit} from 'angular2/core';

import {LoginComponent} from './login.component';
import {HangmanComponent} from './hangman.component';
import {iCurrentUser}  from './currentuser'


@Component({
  selector: 'my-app',
  template: `<div class="container">
      <h2 class="form-signin-heading">{{title}}</h2>
    <my-login (userLoggedIn)=updateUser($event) [ngClass]="{xinvisible:user.isAuthed}"></my-login>
    <my-hangman [ngClass]="{xinvisible:!user.isAuthed}" class="container-fluid"></my-hangman> 
	<div [ngClass]="{xinvisible:!user.isAuthed}" class="container-fluid"> I know you, {{user.extId}} of course :)  </div>
   </div>
  `,
  styles: [`
    .xinvisible { display:none};
  `],
  directives: [LoginComponent, HangmanComponent]
})


export class AppComponent implements OnInit {
  public title = 'Meanwhile in Anthonys galaxy...';
  appClass: string;
  loginClass: string;
  user: iCurrentUser;

  //left here for educational purposes....
  constructor() { }

  ngOnInit() {
    this.user  = {isAuthed:false, extId:""}
   
    if (localStorage.getItem('user') != null) {
      this.user = JSON.parse(localStorage.getItem('user'));
    }
  }

  updateUser(usr: iCurrentUser) {
    this.user = usr;
    localStorage.setItem("user", JSON.stringify(this.user));
  }

}
```