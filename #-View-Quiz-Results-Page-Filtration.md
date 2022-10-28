**Page URL:** `/quiz/<quiz_id>/results`\
**Script Name:** `resources/js/admin/quiz/view_results.js`

# How Filtration Works
All information pertaining to filters is stored in `StudentsList` component state. Three state variables are noteworthy.

## 1. min_score
The basic `min_score` filter used to filter students based on a minimum score in the assessment, is stored in the state variable named, you guessed it, `min_score`:
```javascript
  const [min_score, setMinScore] = useState(0);
```
When we change the value of min_score, the following useEffect hook is triggered:
```javascript
  useEffect(() => {
    ...
  }, [filters, assignmentStatusFilter, min_score]);
```
Notice the `min_score` state variable in the dependency array.
What does this hook do when min_score changes? It filters the original `students` array and stores the filtered list of students in the state variable `filtered_students`. So the useEffect hook callback looks like this:
```javascript
  useEffect(() => {

    setFilteredStudents(
      students.filter((student) => {
        //here we figure out whether or not to display this particular student
        //based on current filter values
      });
    );

  }, [filters, assignmentStatusFilter, min_score]);
```
T `students.filter()` callback returns either `true` or `false`. It returns 
- `true` if this student's application satisfies all current filter values, in which case it becomes part of the final `filtered_array`
- and `false` if it does not, in which case this student is filtered **out** of the `filtered_array`.
The callback computes this boolean return value and names it `show_this_application`:
```javascript
    useEffect(() => {
    setFilteredStudents(
      students.filter((student) => {
        let show_this_application =
          student.percentage_total < min_score ? false : true;
        return show_this_application;
      });
    );

  }, [filters, assignmentStatusFilter, min_score]);
```
That's how we filter based on `min_score`. The rest of the filters follow a similar pattern.

## 2. assignmentStatusFilter
These filters appear as the following dropdown:\
<img width="532" alt="dropdown screenshot image" src="https://user-images.githubusercontent.com/34311857/198552552-57b2556f-4dd2-4cf5-8161-67e36aa3413a.png">\

They are stored in the following state variable:
```javascript
  const [assignmentStatusFilter, setAssignmentStatusFilter] = useState("all");
```
This state variable can have one of the following values:
| Values                     	| Interpretation                                                                                                                                                                      	|
|----------------------------	|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| `all`                        	| Show all                                                                                                                                                                            	|
| `completed-only`             	| Only show students who have completed the entire assessment                                                                                                                         	|
| `not-completed-only`         	| Only show students who have not completed the assessment yet (this includes those who haven't started, and those who have started but not yet completed)                            	|
| `started-only`               	| Only show students who have started the assessment (this excludes those who have not started, and includes those who have started and may or may not have completed the assessment) 	|
| `started-not-completed-only` 	| Only show students whose assessment is started but is incomplete yet                                                                                                                	|
| `not-started-only`           	| Only show students who have not even started their assessment yet                                                                                                                   	|

The default value of this variable is `all` in which case this filter displays all applications. When we change the value of `assignmentStatusFilter`, the same useEffect hook responds (notice dependency array):
```javascript
    useEffect(() => {
    setFilteredStudents(
      students.filter((student) => {
        let show_this_application =
          student.percentage_total < min_score ? false : true;
        return show_this_application;
      });
    );

  }, [filters, assignmentStatusFilter, min_score]);
```

How does this `students.filter()` callback use the `assignmentStatusFilter` variable? We first check if the student satisfies the `min_score` filter. If (s)he does not, then we return false straight away. If (s)he does satisfy the `min_score` filter, then we don't return true straightaway because there is still a chance that the student may be hidden due to failing some other filter condition. So we change to this:

```javascript
    useEffect(() => {
    setFilteredStudents(
      students.filter((student) => {
        let show_this_application =
          student.percentage_total < min_score
            ? false
            : //check other conditions
        return show_this_application;
      });
    );

  }, [filters, assignmentStatusFilter, min_score]);
```
And what are these other conditions? Let's start with `assignmentStatusFilter`. If this filter is set to `all`, that means we can allow this student to be displayed.
```javascript
    useEffect(() => {
    setFilteredStudents(
      students.filter((student) => {
        let show_this_application =
          student.percentage_total < min_score
            ? false
            : assignmentStatusFilter == "all"
            ? true
        return show_this_application;
      });
    );

  }, [filters, assignmentStatusFilter, min_score]);
```

What if `assignmentStatusFilter = 'completed-only'`? Then we check if `student.completed` is `true`. If yes, we return `true` and allow this student to be visible in the filtered results, otherwise we return false.
```javascript
    useEffect(() => {
    setFilteredStudents(
      students.filter((student) => {
        let show_this_application =
          student.percentage_total < min_score
            ? false
            : assignmentStatusFilter == "all"
            ? true
            : assignmentStatusFilter == "completed-only" && student.completed
            ? true
            : false
        return show_this_application;
      });
    );

  }, [filters, assignmentStatusFilter, min_score]);
```
You get the picture from here onwards.

## 3. Most of the `application` filters are present in the `filters` state variable:
```javascript
  const [filters, setFilters] = useState([]);
```
### `filters` array format
We give this `filters` variable a default value in the first useEffect hook. Let's study this value and its format:
```javascript
setFilters([
      {
        title: "Gender",
        name: "gender",
        filter_type: "fixed_values",
        discrepancy_between_value_and_text: false,
        possible_values: genders.map((val) => ({
          value: val,
          checked: false,
        })),
        expand_possible_values: false,
      },
      ...
      {
        title: "Minimum Monthly Family Income",
        name: "monthly_family_income",
        filter_type: "integer_value",
        min: 0,
        max: 200000,
        increment: 5000,
        value: 0,
        unit: "PKR",
      },
    ]);
```
You can see that each object in the `filters` array represents one field in the student's application. You can see the field's human readable `title`, its database column `name`, and other properties such as `filter_type`.

Let's talk about these properties, starting with `filter_type`:
### `filter_type`
The filterable fields in the application can be categorised into two categories based on the values stored in those fields:
#### 1. Integer value fields
These are fields (such as `monthly_family_income` or `salary`) which can have any integer value within a range. We show a slider for this kind of filters (see image):
    <img width="1457" alt="image" src="https://user-images.githubusercontent.com/34311857/198558485-a9d56fec-d7a9-437d-86ab-98604229e06c.png">

If a field has `integer_type` values, its object in the `filters` array looks like this:
```javascript
      {
        title: "Minimum Monthly Family Income",
        name: "monthly_family_income",
        filter_type: "integer_value",
        min: 0,
        max: 200000,
        increment: 5000,
        value: 0,
        unit: "PKR",
      },
```
Notice that it has 5 other properties as well:
- `min`: the minimum value this integer property can have (used for the slider)
- `max`: the maximum value this integer property can have (used for the slider)
- `increment`: how much should the HTML slider (see screenshot above) increment this integer value every time you move it one unit
- `value`: the current value of this filter set using the slider (this is used in filtration)
- `unit`: for displaying next to the slider

#### 2. Fixed value fields
All other fields are `fixed_value` fields in that they can only have one of a limited number of possible values. For example, here are some fields and the possible values they can have:
| Field            	| Values                                         	|
|------------------	|------------------------------------------------	|
| gender           	| male, female, other                            	|
| age_group        	| Under 18, 18-21, 22-24, 25-26, 27-30, Above 30 	|
| bachelors_degree 	| yes, no                                        	|

If a field has `fixed_value` type values, then its object in the `filters` array looks like this:
```javascript
      {
        title: "Gender",
        name: "gender",
        filter_type: "fixed_values",
        discrepancy_between_value_and_text: false,
        possible_values: genders.map((val) => ({
          value: val,
          checked: false,
        })),
        expand_possible_values: false,
      },
```
Notice that it has a few more properties:
- `possible_values`: an array of form:
    ```javascript
    [
      {value: 'male', checked: false }, 
      {value: 'female', checked: false }, 
      {value: 'other', checked: false }
    ]
    ```
  If you check "female" and "other" in the filters, their corresponding `checked` values will become `true` and will be used for filtration.
- `discrepancy_between_value_and_text`: In the case of `gender`, the values stored in the database are `male`, `female`, `other` and these are also what we display to the user. However, in some cases there is a discrepancy between the values stored in the database and what is shown to the user. For example yes/no questions that are stored as booleans in the database:

```javascript
      {
        title: "Do you have computer and internet access?",
        name: "computer_and_internet_access",
        filter_type: "fixed_values",
        discrepancy_between_value_and_text: true,
        possible_values: [
          { text: "Yes", value: 1, checked: false },
          { text: "No", value: 0, checked: false },
        ],
      },
```
In this case, the array of possible values gets an additional property in each value object, which tells us how to display that value to the user because the user may not know that 1 means Yes and 0 means No.

### `filters` array use
Now that we know how the filters array is structured, let's see how it is used in filtration. The filtration is done by the same useEffect hook that handles the `min_score` and `assignmentStatusFilter` filtration. Notice the dependency array:
```javascript
    useEffect(() => {
    setFilteredStudents(
      students.filter((student) => {
        let show_this_application =
          student.percentage_total < min_score
            ? false
            : assignmentStatusFilter == "all"
            ? true
            : assignmentStatusFilter == "completed-only" && student.completed
            ? true
            : assignmentStatusFilter == "not-completed-only" &&
              !student.completed
            ? true
            : assignmentStatusFilter == "started-only" &&
              (student.started || student.completed)
            ? true
            : assignmentStatusFilter == "started-not-completed-only" &&
              student.started &&
              !student.completed
            ? true
            : assignmentStatusFilter == "not-started-only" && !student.started
            ? true
            : false;
        return show_this_application;
      });
    );

  }, [filters, assignmentStatusFilter, min_score]);
```

