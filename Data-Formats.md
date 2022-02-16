##Member Object
### http://localhost:3001/user/:userid
```ts
{
  Member: { 
    id: number;
    first: string;
    last: string;
    preference: 'day' | 'swing' | 'mid';
    nonavail: Date[] | null;
    schedule: Day[];
  }
}
```

##Member Object
### http://localhost:3001/calendar/:day
```ts
{
  Day: {
    month: number;
    day: number; 
    available: true | false; 
    shift: 'day' | 'swing' | 'mid'; 
  }
}
```

```ts
{
  Roster: Member[];
}
```

```ts
{
  Calendar: { 
     date: Date;
     day: Member[];
     swing: Member[];
     mid: Member[];
  }[]
}
```