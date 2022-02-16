## Member Object
http://localhost:3001/member
```ts
{
  MemberList: Member[];
}
```

## Member Object
http://localhost:3001/member/:memberid
```ts
{
  Member: { 
    id: number;
    first: string;
    last: string;
    preference: 'day' | 'swing' | 'mid';
    nonavail: Date[] | null;
    schedule: CalendarDay[];
  }
}
```

## Calendar Object
http://localhost:3001/calendar
```ts
{
  CalendarDay[]
}
```

## CalendarDay Object
http://localhost:3001/calendar/:day
```ts
{
  CalendarDay: {
    day-key: number;
    year: number;
    month: number;
    day: number; 
    available: true | false; 
    shift: 'day' | 'swing' | 'mid'; 
  }
}
```
