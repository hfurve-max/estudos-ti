// Estrutura completa pronta para Next.js + Tailwind + Framer Motion + lucide-react

// pages/index.js
import { useState, useMemo } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { motion, AnimatePresence } from "framer-motion";
import { BookOpen, ChevronDown, ChevronRight, Info } from "lucide-react";

export default function Home() {
  const [expandido, setExpandido] = useState({});
  const [progresso, setProgresso] = useState({});
  const [detalheSubtema, setDetalheSubtema] = useState(null);

  const tempoEstimado = 2; // horas aproximadas por subtema

  const mapaEstudos = {
    "TI": [
      { titulo: "Hardware", filhos: [
        { nome: "Processadores", info: "CPU, cores, threads, frequência e arquitetura.", dicas: ["Leia manuais da Intel e AMD", "Assista vídeos sobre arquitetura de processadores"], links: ["https://www.intel.com", "https://www.amd.com"] },
        { nome: "Memória RAM", info: "Tipos de RAM, DDR, velocidades, latência.", dicas: ["Compare DDR3, DDR4, DDR5"], links: ["https://pt.wikipedia.org/wiki/Mem%C3%B3ria_RAM"] },
        { nome: "Armazenamento", info: "HDD, SSD, NVMe e suas diferenças de desempenho.", dicas: ["Teste velocidades de leitura e escrita"], links: ["https://pt.wikipedia.org/wiki/Disco_r%C3%ADgido"] }
      ]},
      { titulo: "Redes", filhos: [
        { nome: "Modelo OSI", info: "Camadas de rede e suas funções.", dicas: ["Memorize as 7 camadas"], links: ["https://pt.wikipedia.org/wiki/Modelo_OSI"] },
        { nome: "TCP/IP", info: "Protocolos de comunicação e roteamento.", dicas: ["Pratique configuração de IP"], links: ["https://pt.wikipedia.org/wiki/TCP/IP"] }
      ]}
      // Adicione outras áreas conforme necessário
    ]
  };

  const toggleExpandir = (titulo) => setExpandido(prev => ({ ...prev, [titulo]: !prev[titulo] }));
  const toggleSubtopico = (area, sub) => setProgresso(prev => ({ ...prev, [`${area}-${sub}`]: !prev[`${area}-${sub}`] }));
  const calcularProgresso = area => Math.round((area.filhos.filter(sub => progresso[`${area.titulo}-${sub.nome}`]).length / area.filhos.length) * 100);

  const progressoGeral = useMemo(() => {
    const todasAreas = mapaEstudos["TI"];
    const total = todasAreas.reduce((acc, area) => acc + area.filhos.length, 0);
    const feitos = todasAreas.reduce((acc, area) => acc + area.filhos.filter(sub => progresso[`${area.titulo}-${sub.nome}`]).length, 0);
    return Math.round((feitos / total) * 100);
  }, [progresso]);

  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <h1 className="text-3xl font-bold text-center mb-6 flex items-center justify-center gap-2">
        <BookOpen className="w-8 h-8 text-blue-600" /> Página de Estudos de TI
      </h1>

      <div className="max-w-2xl mx-auto mb-8 p-4 bg-white rounded-xl shadow border border-gray-200 text-center">
        <h2 className="text-xl font-semibold mb-2">Progresso Geral</h2>
        <div className="w-full bg-gray-200 rounded-full h-3 mb-2">
          <div className="bg-green-500 h-3 rounded-full" style={{ width: `${progressoGeral}%` }}></div>
        </div>
        <p className="text-gray-600 text-sm">Você concluiu {progressoGeral}% da trilha de TI</p>
      </div>

      <div className="max-w-5xl mx-auto mb-10">
        {mapaEstudos["TI"].map((area, i) => (
          <div key={i} className="bg-white rounded-xl shadow-md border border-gray-200 p-4 mb-4">
            <button onClick={() => toggleExpandir(area.titulo)} className="flex items-center justify-between w-full text-left mb-2">
              <span className="text-lg font-bold text-blue-700">{area.titulo}</span>
              {expandido[area.titulo] ? <ChevronDown className="w-5 h-5 text-gray-600" /> : <ChevronRight className="w-5 h-5 text-gray-600" />}
            </button>
            <div className="w-full bg-gray-200 rounded-full h-2 mb-2">
              <div className="bg-blue-500 h-2 rounded-full" style={{ width: `${calcularProgresso(area)}%` }}></div>
            </div>
            <p className="text-sm text-gray-500 mb-2">{calcularProgresso(area)}% concluído | Tempo restante: {tempoEstimado * (area.filhos.length - area.filhos.filter(sub => progresso[`${area.titulo}-${sub.nome}`]).length)}h</p>

            <AnimatePresence>
              {expandido[area.titulo] && (
                <motion.ul initial={{ opacity: 0, height: 0 }} animate={{ opacity: 1, height: 'auto' }} exit={{ opacity: 0, height: 0 }} transition={{ duration: 0.3 }} className="list-disc list-inside text-gray-600 text-sm mt-2 ml-4 space-y-1">
                  {area.filhos.map((sub, j) => (
                    <li key={j} className="flex flex-col gap-1">
                      <div className="flex items-center gap-2">
                        <input type="checkbox" checked={!!progresso[`${area.titulo}-${sub.nome}`]} onChange={() => toggleSubtopico(area.titulo, sub.nome)} className="w-4 h-4" />
                        <span>{sub.nome}</span>
                        <Button variant="ghost" size="xs" onClick={() => setDetalheSubtema(sub)}>
                          <Info className="w-4 h-4 text-gray-500" />
                        </Button>
                      </div>
                      {detalheSubtema === sub && (
                        <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }} className="ml-6 p-2 bg-gray-50 rounded">
                          <p className="text-gray-700 text-sm mb-1">{sub.info}</p>
                          {sub.dicas && <p className="text-gray-500 text-xs mb-1">Dicas: {sub.dicas.join(", ")}</p>}
                          {sub.links && <p className="text-blue-600 text-xs underline">Links: {sub.links.map((l, idx) => <a key={idx} href={l} target="_blank" rel="noopener noreferrer">{l}</a>).reduce((prev, curr) => [prev, ', ', curr])}</p>}
                        </motion.div>
                      )}
                    </li>
                  ))}
                </motion.ul>
              )}
            </AnimatePresence>
          </div>
        ))}
      </div>
    </div>
  );
}
