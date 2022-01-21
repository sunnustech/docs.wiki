```js
const db = {
  participants: [
    {
      group_title: 'Alpha Warriors',
      group_id: 'laskdjlaksdfjlaksjdf',
      member_emails: [
        'khang@gmail.com',
        'klang@gmail.com',
        'kkang@gmail.com',
        'k.ang@gmail.com',
      ],
      member_hp: ['0092384', '0092384', '0092384', '0092384'],
    },
    {
      group_title: 'Charlie Tigers',
      group_id: 'lkadsfjlaksdjflkadjf',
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
