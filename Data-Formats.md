```json
Member: { id: number; first: string; last: string; preference: 'day' | 'swing' | 'mid'; nonavail: Date[] | null schedule: Day[] }
```

```json
Day: { month: number; day: number; available: true | false; shift: 'day' | 'swing' | 'mid'; }
```

```json
Roster: Member[];
```

```json
Calendar: { date: Date; day: Member[]; swing: Member[]; mid: Member[]; }[]
```