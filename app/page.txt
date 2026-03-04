export default function Home() {
  return (
    <main style={{
      fontFamily: "Arial",
      padding: "60px",
      maxWidth: "900px",
      margin: "auto"
    }}>
      
      <h1 style={{fontSize: "42px", marginBottom: "10px"}}>
        Juan Carlos Camacho
      </h1>

      <h2 style={{color: "#555", marginBottom: "40px"}}>
        Abogado litigante · Fundador de la Academia Boliviana de Litigación
      </h2>

      <section style={{marginBottom: "40px"}}>
        <h3>Sobre mí</h3>
        <p>
          Soy abogado litigante dedicado a la defensa estratégica en procesos penales
          y al desarrollo de técnicas modernas de litigación oral. A través de la
          Academia Boliviana de Litigación formo a abogados en habilidades reales
          de juicio.
        </p>
      </section>

      <section style={{marginBottom: "40px"}}>
        <h3>Entrenamientos y cursos</h3>
        <ul>
          <li>Entrenamiento intensivo en juicio oral</li>
          <li>Curso de interrogatorio y contraexamen</li>
          <li>Programas de formación para abogados litigantes</li>
        </ul>
      </section>

      <section style={{marginBottom: "40px"}}>
        <h3>Artículos y análisis jurídico</h3>
        <p>
          En este espacio publico reflexiones sobre litigación, derecho penal,
          sistema judicial y coyuntura jurídica en Bolivia.
        </p>
      </section>

      <section>
        <h3>Contacto</h3>
        <p>Email: contacto@juancarloscamacho.network</p>
        <p>La Paz · Bolivia</p>
      </section>

    </main>
  );
}