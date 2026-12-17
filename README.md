import { createFileRoute, Link } from '@tanstack/react-router';
import { useSuspenseQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { useServerFn } from '@tanstack/react-start';
import { useState, useEffect } from 'react';
import { BookOpen, Search, Plus, ArrowUpRight, ArrowRight, Play, Grid2X2, Code2, Languages, BriefcaseBusiness, Palette, Sparkles, GraduationCap, ShieldCheck, Link2, SlidersHorizontal, CircleHelp, ChevronLeft, ChevronRight, X, Trash2, Youtube, HardDrive, Send, Menu } from 'lucide-react';
import { toast } from 'sonner';
import { libraryQuery } from '@/lib/library-query';
import { parseVideoLink } from '@/lib/video-links';
import { removeVideo } from '@/lib/videos.functions';
import { useAdmin } from '@/hooks/use-admin';
import { AdminDialog } from '@/components/admin-dialog';
import { HelpDialog, VideoDialog, type PlayableVideo } from '@/components/video-dialog';
import learningArt from '@/assets/learning-still.asset.json';

const categoryItems = [
  { name: 'Tecnologia', Icon: Code2 }, { name: 'Idiomas', Icon: Languages },
  { name: 'Negócios', Icon: BriefcaseBusiness }, { name: 'Criatividade', Icon: Palette },
  { name: 'Desenvolvimento pessoal', Icon: Sparkles }, { name: 'Geral', Icon: BookOpen },
];
export const Route = createFileRoute('/')({
  validateSearch: (raw: Record<string, unknown>): { q?: string; category?: string; provider?: string; page?: number } => ({
    ...(typeof raw['q'] === 'string' && raw['q'] ? { q: raw['q'].slice(0, 120) } : {}),
    ...(typeof raw['category'] === 'string' && raw['category'] ? { category: raw['category'].slice(0, 60) } : {}),
    ...(typeof raw['provider'] === 'string' && raw['provider'] ? { provider: raw['provider'] } : {}),
    ...(Number(raw['page']) > 1 ? { page: Math.min(10000, Math.floor(Number(raw['page']))) } : {}),
  }),
  loaderDeps: ({ search }) => search,
  loader: ({ context, deps }) => context.queryClient.ensureQueryData(libraryQuery(deps)),
  head: () => ({ meta: [
    { title: 'Diversos Cursos — Um play, novas possibilidades' },
    { name: 'description', content: 'Uma biblioteca aberta para aprender no seu ritmo. Assista a vídeos de YouTube, Google Drive e Telegram em um só lugar, sem conectar contas.' },
    { property: 'og:title', content: 'Diversos Cursos — Um play, novas possibilidades' },
    { property: 'og:description', content: 'Explore a biblioteca, escolha um vídeo e aperte play. Aprender pode ser simples.' },
    { property: 'og:type', content: 'website' }, { name: 'twitter:card', content: 'summary_large_image' },
  ] }),
  errorComponent: ({ reset }) => <div className="load-error"><BookOpen size={36}/><h1>Não conseguimos abrir a biblioteca</h1><p>Verifique sua conexão e tente novamente.</p><button className="button primary" onClick={reset}>Tentar novamente</button></div>,
  notFoundComponent: () => <div className="load-error"><h1>Página não encontrada</h1><Link to="/" className="button primary">Ir para a biblioteca</Link></div>,
  component: Library,
});

function Library() {
  const filters = Route.useSearch();
  const navigate = Route.useNavigate();
  const { data } = useSuspenseQuery(libraryQuery(filters));
  const [searchText, setSearchText] = useState(filters.q ?? '');
  const [adminOpen, setAdminOpen] = useState(false);
  const [helpOpen, setHelpOpen] = useState(false);
  const [menuOpen, setMenuOpen] = useState(false);
  const [video, setVideo] = useState<PlayableVideo | null>(null);
  const { session, isAdmin, ready } = useAdmin();
  const queryClient = useQueryClient();
  const remove = useServerFn(removeVideo);
  const deletion = useMutation({ mutationFn: remove, onSuccess: () => { void queryClient.invalidateQueries({ queryKey: ['library'] }); toast.success('Vídeo removido.'); }, onError: () => toast.error('Não foi possível remover o vídeo.') });
  const changeCategory = (category: string) => { void navigate({ to: '/', search: prev => ({ ...prev, category: category || undefined, page: undefined }) }); setMenuOpen(false); };
  const currentPage = filters.page ?? 1;
  const totalPages = Math.ceil(data.count / 12);
  const activeFilters = Boolean(filters.q || filters.category || filters.provider);
  useEffect(() => {
    setSearchText(filters.q ?? '');
  }, [filters.q]);
  useEffect(() => {
    if (totalPages > 0 && currentPage > totalPages) {
      void navigate({ to: '/', search: prev => ({ ...prev, page: totalPages }), replace: true });
    }
  }, [currentPage, totalPages, navigate]);
  return <div className="app-layout">
    {menuOpen && <button className="mobile-scrim" aria-label="Fechar menu" onClick={() => setMenuOpen(false)}/>}
    <aside className={`sidebar ${menuOpen ? 'is-open' : ''}`}>
      <Link to="/" className="brand" aria-label="Diversos Cursos, início"><span className="brand-mark"><BookOpen size={25}/><span/></span><span>Diversos<span className="brand-second">Cursos<span className="brand-dot">.</span></span></span></Link>
      <div className="sidebar-label">SEU ESPAÇO PARA APRENDER</div>
      <nav aria-label="Biblioteca e categorias"><button className={`nav-item ${!filters.category ? 'active' : ''}`} onClick={() => changeCategory('')}><Grid2X2 size={19}/><span>Biblioteca</span><span className="nav-count">{data.total}</span></button>
        <div className="sidebar-label category-label">CATEGORIAS</div>
        {categoryItems.map(({ name, Icon }) => <button key={name} className={`nav-item ${filters.category === name ? 'active' : ''}`} onClick={() => changeCategory(name)}><Icon size={18}/><span>{name}</span></button>)}
      </nav>
      <div className="sidebar-bottom"><div className="sidebar-tip"><span className="tip-icon"><Sparkles size={20}/></span><h3>O próximo passo<br/>começa com um play.</h3><p>Um novo conhecimento.<br/>Uma nova possibilidade.</p><button onClick={() => setHelpOpen(true)}>Conheça o projeto <ArrowUpRight size={16}/></button></div><button className="sidebar-help" onClick={() => setHelpOpen(true)}><CircleHelp size={18}/> Como funciona</button><span className="sidebar-copyright">© {new Date().getFullYear()} Diversos Cursos</span></div>
    </aside>
    <div className="main-area"><header className="topbar"><div className="breadcrumb"><button className="mobile-menu" aria-label="Abrir menu" onClick={() => setMenuOpen(true)}><Menu size={22}/></button><span>Seu espaço de aprendizado</span><span className="breadcrumb-separator">/</span><strong>Biblioteca</strong></div><div className="header-actions"><span className="public-label"><span/> Acesso livre</span><button className="admin-access" onClick={() => setAdminOpen(true)} data-testid={ready ? 'access-ready' : undefined}><ShieldCheck size={17}/><span>{isAdmin ? 'Administrador' : 'Área do administrador'}</span></button></div></header>
    <main className="page-content">
      <section className="welcome-row"><div><div className="eyebrow"><span/> APRENDA ALGO NOVO, TODOS OS DIAS</div><h1>Um play. Novas possibilidades<span>.</span></h1><p>Conhecimento de diferentes lugares, reunido aqui para você.</p></div><button className="button primary add-button" onClick={() => setAdminOpen(true)}><Plus size={18}/> Adicionar vídeos</button></section>
      <section className="hero-card" aria-label="Boas-vindas à biblioteca"><div className="hero-copy"><div className="hero-kicker"><Sparkles size={15}/> CURIOSIDADE É SÓ O COMEÇO</div><h2>Seu próximo aprendizado<br/>está a um <span>play de distância.</span></h2><p>Explore, descubra e assista no seu ritmo.<br/>Sem conectar contas. Sem complicação.</p><button className="button hero-button" onClick={() => document.getElementById('biblioteca')?.scrollIntoView({ behavior: 'smooth' })}>Explorar biblioteca <ArrowRight size={18}/></button><div className="hero-footnote"><ShieldCheck size={14}/> Livre para assistir. Feito para aprender.</div></div><img className="hero-art" src={learningArt.url} alt="Ilustração de um notebook, livros e fones em tons de lilás" fetchPriority="high"/><div className="hero-floating"><span><Play size={12} fill="currentColor"/></span> Aprenda no seu ritmo</div></section>
      <section className="benefits" aria-label="Como os vídeos funcionam"><div><span className="benefit-icon"><Link2 size={20}/></span><section><h3>Vários lugares, um só espaço</h3><p>YouTube, Google Drive e Telegram</p></section></div><div><span className="benefit-icon"><Play size={20}/></span><section><h3>É só apertar play</h3><p>Assista sem sair da biblioteca</p></section></div><div><span className="benefit-icon"><GraduationCap size={22}/></span><section><h3>Aprendizado para todos</h3><p>Sem cadastro para assistir</p></section></div></section>
      <section id="biblioteca" className="library-section"><div className="section-heading"><div><h2>Sua biblioteca <span>{data.total}</span></h2><p>Escolha o que você quer aprender hoje.</p></div><div className="library-view"><Grid2X2 size={17}/><span>Todos os vídeos</span></div></div>
        <div className="filter-row"><form className="search-box" onSubmit={event => { event.preventDefault(); void navigate({ to: '/', search: prev => ({ ...prev, q: searchText || undefined, page: undefined }) }); }}><Search size={19}/><input aria-label="Buscar vídeos" value={searchText} maxLength={120} onChange={event => setSearchText(event.target.value)} placeholder="O que você quer aprender?"/>{searchText && <button type="button" aria-label="Limpar busca" onClick={() => { setSearchText(''); void navigate({ to: '/', search: prev => ({ ...prev, q: undefined, page: undefined }) }); }}><X size={16}/></button>}<button className="search-submit" type="submit">Buscar</button></form><label className="provider-filter"><SlidersHorizontal size={17}/><select aria-label="Filtrar por plataforma" value={filters.provider ?? ''} onChange={event => { void navigate({ to: '/', search: prev => ({ ...prev, provider: event.target.value || undefined, page: undefined }) }); }}><option value="">Todas as plataformas</option><option>YouTube</option><option>Google Drive</option><option>Telegram</option></select></label></div>
        <div className="category-chips"><button className={!filters.category ? 'selected' : ''} onClick={() => changeCategory('')}><Grid2X2 size={14}/> Todos</button>{categoryItems.map(({ name, Icon }) => <button className={filters.category === name ? 'selected' : ''} key={name} onClick={() => changeCategory(name)}><Icon size={15}/>{name}</button>)}</div>
        {data.videos.length ? <div className="video-grid">{data.videos.map((item, index) => {
          let source = null; try { source = parseVideoLink(item.url); } catch { /* The player shows a fallback. */ }
          const SourceIcon = item.provider === 'YouTube' ? Youtube : item.provider === 'Telegram' ? Send : HardDrive;
          return <article className={`video-card cover-${index % 4}`} key={item.id}><button className="video-cover" onClick={() => setVideo(item)} aria-label={`Assistir ${item.title}`}><span className="cover-category">{item.category}</span><div className="cover-graphic"><BookOpen size={48} strokeWidth={1}/></div><span className="play-circle"><Play size={22} fill="currentColor"/></span><span className="video-source"><SourceIcon size={14}/>{item.provider}</span></button><div className="video-details"><h3>{item.title}</h3><div><span>{item.category}</span><button onClick={() => setVideo(item)}>Assistir <ArrowUpRight size={16}/></button></div>{isAdmin && <button className="delete-video" aria-label={`Remover ${item.title}`} disabled={deletion.isPending} onClick={() => { if (window.confirm(`Remover “${item.title}” da biblioteca?`)) deletion.mutate({ data: { id: item.id } }); }}><Trash2 size={14}/> Remover</button>}</div></article>;
        })}</div> : <div className="empty-library"><div className="empty-art"><div className="empty-card back"/><div className="empty-card front"><Play size={26} fill="currentColor"/></div><span className="empty-spark"><Sparkles size={16}/></span></div><h3>{activeFilters ? 'Nenhum vídeo encontrado' : 'Grandes aprendizados começam aqui'}</h3><p>{activeFilters ? 'Tente outro título, categoria ou plataforma.' : 'A biblioteca está pronta para receber os primeiros vídeos.\nAssim que forem adicionados, você poderá assistir por aqui.'}</p>{activeFilters ? <button className="button secondary" onClick={() => { setSearchText(''); void navigate({ to: '/', search: {} }); }}>Limpar filtros <X size={15}/></button> : <button className="button secondary" onClick={() => setAdminOpen(true)}><Plus size={17}/> Adicionar os primeiros vídeos</button>}<div className="empty-platforms"><Youtube size={16}/><span>YouTube</span><span>·</span><HardDrive size={15}/><span>Google Drive</span><span>·</span><Send size={15}/><span>Telegram</span></div></div>}
        {totalPages > 1 && <div className="pagination"><button disabled={currentPage <= 1} onClick={() => { void navigate({ to: '/', search: prev => ({ ...prev, page: currentPage - 1 }) }); }}><ChevronLeft size={18}/> Anterior</button><span>Página {currentPage} de {totalPages}</span><button disabled={currentPage >= totalPages} onClick={() => { void navigate({ to: '/', search: prev => ({ ...prev, page: currentPage + 1 }) }); }}>Próxima <ChevronRight size={18}/></button></div>}
      </section>
      <section className="bottom-banner"><div className="bottom-banner-icon"><BookOpen size={22}/></div><div><h3>Conhecimento não precisa de barreiras.</h3><p>Links públicos. Um só lugar. Infinitas possibilidades de aprender.</p></div><button onClick={() => setHelpOpen(true)}>Como funciona <ArrowUpRight size={17}/></button></section>
      <footer className="page-footer"><span>Feito para quem nunca para de aprender.</span><span><ShieldCheck size={14}/> Sem cadastro para assistir</span></footer>
    </main></div>
    <AdminDialog open={adminOpen} onOpenChange={setAdminOpen} session={session} isAdmin={isAdmin}/><HelpDialog open={helpOpen} onOpenChange={setHelpOpen}/><VideoDialog video={video} onClose={() => setVideo(null)}/>
  </div>;
}
