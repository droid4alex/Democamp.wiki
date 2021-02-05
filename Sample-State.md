```js
{
  entities:{
    users:{
      1: {
        id: 1,
        name: "Alex",
        email: "test5000@gmail.com"
      },
      2: {
        id: 2,
        name: "Jane Doe",
        email: "jdoe9182@gmail.com"
      },
    },
    teams:{
      1: {
        id: 1,
        name: "HR Dept",
        description: "testing, testing"
      },
      2: {
        id: 2,
        name: "Finance Dept",
        description: "finance team"
      },
    },
    team_todos:{
      1: {
        id: 1,
        title: "Recruit",
        body: "Hire necessary team members",
        status: false,
        team_id: 1,
        assignee_id: 1
    },
      2: {
        id: 2,
        title: "Decide on office expenses",
        body: "Do we need more money for office amenities?",
        status: false,
        team_id: 2,
        assignee_id: 2
    },
    team_posts:{
      1: {
        id: 1,
        title: "Who to recruit?",
        body: "We need more members!",
        team_id: 1,
        author_id: 1
    },
      2: {
        id: 2,
        title: "Budget",
        body: "Lets continue to discuss our financial situation",
        team_id: 2,
        author_id: 2
    },
    team_replies:{
      1: {
        id: 1,
        body: "Found a potential new advisor, I will draft the interview questions",
        post_id: 1,
        author_id: 2
    },
      2: {
        id: 2,
        body: "Company is doing fine, I'm worried about my own finances!",
        post_id: 2,
        author_id: 1
    },
    projects:{
      1: {
        id: 1,
        title: "Update system",
        description: "Ongoing system updates"
      },
      2: {
        id: 2,
        title: "Customer outreach",
        description: "Gather valued customers and feedback"
      },
    },
    project_todos:{
      1: {
        id: 1,
        title: "Scope & Prioritization",
        body: "Decide on opportunities and feasibility",
        status: false,
        project_id: 1,
        assignee_id: 1
    },
      2: {
        id: 2,
        title: "Update feedback request",
        body: "Complete update and send out emails",
        status: false,
        project_id: 2,
        assignee_id: 2
    },
    project_posts:{
      1: {
        id: 1,
        title: "Guidance for devs",
        body: "Lets discuss our biggest system issues",
        project_id: 1,
        author_id: 1
    },
      2: {
        id: 2,
        title: "Guidance for feedback",
        body: "Our process needs more standardization",
        project_id: 2,
        author_id: 2
    },
    project_replies:{
      1: {
        id: 1,
        body: "Our customers really don't like the pop-ups",
        post_id: 1,
        author_id: 2
    },
      2: {
        id: 2,
        body: "Emails are our preferred method to get customer feedback",
        post_id: 2,
        author_id: 1
    },
  ui:{
    loading: true/false
  },
  errors:{
    login: ["Invalid credentials"]
  },
  session: {
    currentUserId: 1
  }
}