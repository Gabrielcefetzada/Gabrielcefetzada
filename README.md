<h1 align="center">
  ⭐⭐ Hello everyone ⭐⭐
</h1>
 
  ```php
    <?php
    class Education {
      public string $area;
      public string $institution;
      public string $degree;
      public string $status;

      public function __construct(string $area, string $degree, string $institution, string $status) {
        $this->area = $area;
        $this->institution = $institution;
        $this->degree = $degree;
        $this->status = $status;
      }
    }

    $gabriel = [
      'age' => 24,
      'location' => 'Brazil',
      'currentJob' => 'Software Engineer',
      'education' => [
        new Education('Computer Network', 'Technical', 'CEFET-MG', 'Graduated'),
        new Education('Software Engineering', 'BS', 'PUC Minas', 'Graduated')
      ]
    ];

    var_dump($gabriel);
    ?>
  ```
