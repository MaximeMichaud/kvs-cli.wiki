# KVS CLI Testing Guidelines

## Coverage Targets

| Niveau | Cible | Impact |
|--------|-------|--------|
| **80%+** | Recommandé | 30% moins de bugs post-release |
| **70-75%** | Minimum acceptable | Code critique couvert |
| **100%** | Non nécessaire | Focus qualité > chiffres |

**Priorité**: Branch coverage > Line coverage (35% moins de bugs en production)

---

## Structure des Tests (Pattern AAA)

```php
#[CoversClass(VideoCommand::class)]
class VideoCommandTest extends TestCase
{
    public function testListVideosReturnsSuccess(): void
    {
        // Arrange - Setup
        $command = $this->application->find('video');
        $tester = new CommandTester($command);

        // Act - Execute
        $tester->execute(['action' => 'list', '--limit' => '5']);

        // Assert - Verify
        $tester->assertCommandIsSuccessful();
        $this->assertStringContainsString('video_id', $tester->getDisplay());
    }
}
```

---

## Testing Symfony Console Commands

### CommandTester Basics

```php
use Symfony\Component\Console\Tester\CommandTester;

$command = $application->find('command-name');
$tester = new CommandTester($command);

// Execute with arguments and options
$tester->execute([
    'action' => 'list',           // Argument
    '--limit' => '10',            // Option with value
    '--verbose' => true,          // Boolean flag (VALUE_NONE)
    '--fields' => ['id', 'name'], // Array option
]);

// Assertions
$tester->assertCommandIsSuccessful();
$output = $tester->getDisplay();
$exitCode = $tester->getStatusCode();
```

### ApplicationTester (pour les events)

```php
use Symfony\Component\Console\Tester\ApplicationTester;

$app = new Application();
$app->setAutoExit(false); // IMPORTANT!

$tester = new ApplicationTester($app);
$tester->run(['command' => 'video', 'action' => 'list']);
```

---

## DataProviders

### Syntaxe de Base

```php
#[DataProvider('provideVideoStatuses')]
public function testStatusFormatting(int $status, string $expected): void
{
    $result = StatusFormatter::formatVideoStatus($status);
    $this->assertStringContainsString($expected, $result);
}

public static function provideVideoStatuses(): array
{
    return [
        'active status' => [1, 'Active'],
        'disabled status' => [0, 'Disabled'],
        'error status' => [2, 'Error'],
    ];
}
```

### Edge Cases et Boundary Testing

```php
public static function provideLimitValues(): array
{
    return [
        'zero limit' => [0, 0],
        'negative limit' => [-1, 0],        // Edge case
        'normal limit' => [10, 10],
        'max limit' => [PHP_INT_MAX, 1000], // Boundary
        'null becomes default' => [null, 50],
    ];
}
```

### Yield pour Lisibilité

```php
public static function provideInvalidInputs(): iterable
{
    yield 'empty string' => ['', 'error'];
    yield 'whitespace only' => ['   ', 'error'];
    yield 'special chars' => ['<script>', 'error'];
    yield 'sql injection' => ["'; DROP TABLE--", 'error'];
}
```

---

## Attributs PHPUnit 10+

```php
#[CoversClass(VideoCommand::class)]      // Déclare la classe testée
#[UsesClass(Configuration::class)]        // Dépendances utilisées
#[DataProvider('provideTestCases')]       // Data provider
#[Group('unit')]                          // Groupement
#[Small]                                  // Test rapide < 100ms
#[Medium]                                 // Test moyen < 1s
#[Large]                                  // Test lent > 1s
```

---

## Quoi Tester en Priorité

### 1. Code Complexe (Haute Priorité)
- Fonctions avec plusieurs conditions/branches
- Logique métier critique
- Parsing et validation d'entrées

### 2. Error Handling
```php
public function testCommandFailsWithInvalidPath(): void
{
    $tester->execute(['--path' => '/nonexistent']);

    $this->assertEquals(1, $tester->getStatusCode());
    $this->assertStringContainsString('not found', $tester->getDisplay());
}
```

### 3. Edge Cases
- Valeurs nulles/vides
- Limites (0, négatifs, très grands nombres)
- Caractères spéciaux
- Entrées malformées

### 4. Outputs Formats
```php
#[DataProvider('provideOutputFormats')]
public function testOutputFormats(string $format, string $contains): void
{
    $tester->execute(['--format' => $format]);
    $this->assertStringContainsString($contains, $tester->getDisplay());
}

public static function provideOutputFormats(): array
{
    return [
        'table format' => ['table', '┌'],
        'json format' => ['json', '{'],
        'csv format' => ['csv', ','],
        'count format' => ['count', 'Total:'],
    ];
}
```

---

## Ce qu'il NE FAUT PAS Tester

- Getters/setters triviaux
- Code tiers (vendors)
- Constructeurs simples sans logique
- Code généré automatiquement

---

## Assertions SymfonyStyle Output

Pour éviter les problèmes de formatage avec SymfonyStyle:

```php
protected static function captureConsoleOutput(\Closure $closure): string
{
    $output = new BufferedOutput();
    $io = new SymfonyStyle(new ArrayInput([]), $output);
    $closure($io);
    return $output->fetch();
}

public function testErrorMessage(): void
{
    $expected = self::captureConsoleOutput(fn($io) => $io->error('Test error'));
    // Compare avec l'output réel
}
```

---

## Configuration phpunit.xml

```xml
<phpunit
    beStrictAboutCoverageMetadata="true"
    failOnRisky="true"
    failOnWarning="true">

    <coverage includeUncoveredFiles="true">
        <report>
            <html outputDirectory="coverage-report"/>
            <text outputFile="coverage.txt"/>
        </report>
    </coverage>

    <source>
        <include>
            <directory suffix=".php">src</directory>
        </include>
        <exclude>
            <directory>vendor</directory>
        </exclude>
    </source>
</phpunit>
```

---

## Commandes Utiles

```bash
# Run tous les tests
./vendor/bin/phpunit

# Avec couverture texte
./vendor/bin/phpunit --coverage-text

# Exclure un groupe
./vendor/bin/phpunit --exclude-group=integration

# Un seul fichier
./vendor/bin/phpunit tests/VideoCommandTest.php

# Un seul test
./vendor/bin/phpunit --filter=testListVideos

# Verbose avec testdox
./vendor/bin/phpunit --testdox -v
```

---

## Sources

- [PHPUnit 10.5 Manual - Code Coverage](https://docs.phpunit.de/en/10.5/code-coverage.html)
- [PHPUnit Best Practices 2025](https://gnugat.github.io/2025/07/31/phpunit-best-practices.html)
- [Symfony Console Testing](https://symfony.com/doc/current/console.html)
- [DataProviders Best Practices](https://blog.martinhujer.cz/how-to-use-data-providers-in-phpunit/)
- [Asserting Console Output](https://localheinz.com/articles/2022/08/29/asserting-the-output-of-symfony-console-commands/)
