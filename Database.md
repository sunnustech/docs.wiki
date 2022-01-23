## Schema

* [Participants](#participants)
* [TSS](#tss)
* [SOAR](#soar)
* [Stage & Fringe](#stage--fringe)

### Participants

```js
const participants = [
  {
    group_title: 'Alpha Warriors',
    group_id: 'laskdjlaksdfjlaksjdf',
    member_emails: [
      'khang@gmail.com',
      'kevin@gmail.com',
      'hexiang@gmail.com',
      'nevin@gmail.com',
    ],
    member_hp: ['12345678', '87654321', '98765432', '23456789'],
  },
  {
    group_title: 'Charlie Tigers',
    group_id: 'lkadsfjlaksdjflkadjf',
    member_emails: ['...'],
    member_hp: ['...'],
  },
]
```

### TSS

```js
const db = {
  participants: [
    {
      group_title: 'Alpha Warriors',
      group_id: 'laskdjlaksdfjlaksjdf',
      member_emails: [
        'khang@gmail.com',
        'kevin@gmail.com',
        'hexiang@gmail.com',
        'nevin@gmail.com',
      ],
      member_hp: ['12345678', '87654321', '98765432', '23456789'],
    },
    {
      group_title: 'Charlie Tigers',
      group_id: 'lkadsfjlaksdjflkadjf',
      member_emails: [...],
      member_hp: [...],
    },
  ],
  TSS: {
    first_32: [['Alpha Warriors', 'Charlie Tigers']],
    schedule: [
      {
        title: 'Dodgeball Semi-finals',
        time: '3:00pm',
        venue: 'Court 3',
      },
      {
        title: 'Prize Presentation',
        time: '3:00pm',
        venue: 'Court 3',
      },
    ],
  },
  SOAR: {
    rotation_matrix: {
      physical: [
        {
          location: 'human readable',
          game_title: 'YeetBall',
          details: "instructions",
          google_map_pin_url: "https://goo.gl/maps/1Zrg21yeCGQJGhK18",
          coordinates: {
            lat: 9,
            long: 10,
          },
          timetable: [
            {
              time: '3:00pm',
              group_title: "Alpha Warriors" 
            },
            {
              time: '3:30pm',
              group_title: "Charlie Tigers" 
            }
          ]
        },
      ],
      virtual: [],
    },
  },
}
```

### SOAR

### Stage & Fringe
