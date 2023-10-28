# PHPUnit will be used for Unit Testing.


PHPUnit testing is a testing framework for PHP, that can be easily installed via composer.

_**Install composer first.**_


# Installation Guide:

[PHPUnit Documentation](https://phpunit.de/)

## Video Tutorial that was followed: 

[Video guide on installing PHPunit](https://www.youtube.com/watch?v=9-X_b_fxmRM)


# Test Case

A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs.

# Test Suite 

A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.

# Test Runner

A test runner is a component that orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests. In this case, the runner is used through the terminal.

# Example:

class CalculatorTest extends TestCase {

    public function testAdd() {
        $calculator = new Calculator();
        $result = $calculator->add(2, 3);
        $this->assertEquals(5, $result);

    }

    public function testSubtract() {
        $calculator = new Calculator();
        $result = $calculator->subtract(5, 3);
        $this->assertEquals(2, $result);
    }
}

# Sample output of home page features

![test](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/26fe6c3d-58dc-4e95-97ce-41e312a632e5)




