```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'mohitooo@gmail.com',
        firstName: 'M',
        lastName: 'D'
      }
    }
    packs: {
      1: {
      id: 1,
      name: 'Winterfell',
      date: "2020-03-19 - 2020-04-01",
      members: [1,2,3],
      packLeader: 1
      }
    }
    schedules: {
      1: {
        id: 1,
        packId: 1,
        destination: 'Rome',
        date: '2020-03-19 - 2020-03-24',
        events: [1,2,3]
      }
    },
    events: {
      1: {
        id: 1,
        title: 'Colosseum',
        description: 'Visiting pope',
        address: '',
        time: '08:00',
        cost: 0, default: 0
      }
    },
    recommendations: {
      1: {
        id: 1,
        title: '',
        address: '',
        time: ''
      }
    }
    expenses: {
      1: {
        id: 1,
        userId: 1,
        chargeeIds: [2,3,4],
        category: 'Airfare',
        amount: 2000  
      }
    }
    photos: {
      1: {
      id: 1,
      title: 'optional',
      authorId: 1,
      packId: 1
      }
    },
    videos: {
      1: {
      id: 1,
      title: 'optional',
      authorId: 1,
      packId: 1
      }
    }
  }
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"]
  },
  session: { currentUserId: 1 }
  }
}

```