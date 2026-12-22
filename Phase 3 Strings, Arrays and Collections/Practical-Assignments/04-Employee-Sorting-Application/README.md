# Assignment 04: Employee Sorting Application

## Objective
Store employee records and support multiple sorting options.

## Concepts
OOP, List, Comparator, method references, sorting, menu-driven design.

## Employee fields
- `employeeId` (unique)
- `name`
- `department`
- `salary`

## Functional requirements
1. Add employees and reject duplicate IDs.
2. List employees.
3. Sort by name ascending.
4. Sort by salary descending.
5. Sort by department, then name.
6. Search by employee ID.
7. Display the highest-paid employee.
8. Validate non-blank names/departments and non-negative salary.

## Suggested comparator examples
```java
Comparator<Employee> bySalary =
    Comparator.comparingDouble(Employee::getSalary).reversed();

Comparator<Employee> byDepartmentThenName =
    Comparator.comparing(Employee::getDepartment)
              .thenComparing(Employee::getName);
```

## Acceptance criteria
- [ ] Multiple sort modes work correctly.
- [ ] Ties have a documented tie-breaker.
- [ ] Invalid employee data is rejected.
- [ ] Sorting does not lose or duplicate records.
- [ ] Data and presentation logic are separated.

## Extension
Add salary range filtering and export a CSV report.
